# ExecuteScript examples

> **Introduced in version:** `27.1.1.96`

Send JavaScript source as the body of each [`ExecuteScript` request](../../domain-api/operations/execute-script.md). The `BeginTransaction` and `EndTransaction` requests use JSON. The instance needs the [X21 Advanced BPM license](../concepts/security.md), and normal Domain permissions apply.

## Read and log a bounded result

```http
POST /api/domain/odata/ExecuteScript
Content-Type: text/plain
Authorization: Bearer <access-token>

const customers = Domain.Crm.Sales.CustomersRepository.query(
    { active: true }, { fetch: 10 });
console.log("Active customers fetched: " + customers.Count);
```

The response's `console` field contains only the output from this request. For example, if the query returns three customers, the value is `"Active customers fetched: 3\n"`. A script that writes nothing returns `null` in this field.

## Update and explicitly commit a standalone call

This example deactivates a customer and commits the change immediately. Replace the sample GUID with the ID of a customer you intend to deactivate.

```http
POST /api/domain/odata/ExecuteScript
Content-Type: text/plain
Authorization: Bearer <access-token>

const customer = Domain.Crm.Sales.CustomersRepository.getById(
    "11111111-1111-4111-8111-111111111111");
if (customer === null)
    throw new Error("Customer not found.");

customer.Active = false;
Transaction.commit();
console.log("Customer updated.");
```

Without `Transaction.commit()`, the change would be discarded when the standalone call finishes.

## Run a script in an external transaction

When the calling application manages the transaction, it can inspect the changes made by the script before deciding whether to commit or roll them back.

In this example, the script deactivates a customer and the caller rolls back the change. Replace the sample GUID with the ID of an active customer and send all three requests in the same session.

**1. Start the transaction.** The response body contains the transaction ID as plain text.

```http
POST /api/domain/odata/BeginTransaction
Content-Type: application/json
Authorization: Bearer <access-token>

{ "model": "common" }
```

**2. Run the script.** Pass the ID from step 1 in the `TransactionId` header to run the script in the caller's transaction. Use the same header in step 3.

The [`allowExternalEffects=false`](../../domain-api/operations/execute-script.md#external-effects) query parameter is **optional**. This example uses it because rolling back a customer update cannot undo an email or HTTP request. If you omit it, external effects remain enabled and the caller still controls the transaction.

```http
POST /api/domain/odata/ExecuteScript?allowExternalEffects=false
Content-Type: text/plain
Authorization: Bearer <access-token>
TransactionId: <transaction-id>

const customer = Domain.Crm.Sales.CustomersRepository.getById(
    "11111111-1111-4111-8111-111111111111");
if (customer === null)
    throw new Error("Customer not found.");

customer.Active = false;
console.log("Customer active: " + customer.Active);
```

The `console` field shows `"Customer active: false\n"` while the change is still pending.

**3. Roll back the change.** Send this request even if the script failed.

```http
POST /api/domain/odata/EndTransaction
Content-Type: application/json
Authorization: Bearer <access-token>
TransactionId: <transaction-id>

{ "commit": false }
```

After rollback, the customer is still active. To save pending changes in an [external transaction](../../domain-api/operations/execute-script.md#external-transaction-control), use `{"commit": true}` in step 3 and confirm that `EndTransaction` succeeds.

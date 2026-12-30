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

The response contains execution metadata and captured console output. It does not use the managed-script `{ "parameters": ..., "returnValue": ... }` envelope.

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

Here the caller rolls back the customer update. Replace the sample GUID with the ID of an active customer and send all three requests in the same session.

**1. Start the transaction.** The response body contains the transaction ID as plain text.

```http
POST /api/domain/odata/BeginTransaction
Content-Type: application/json
Authorization: Bearer <access-token>

{ "model": "common" }
```

**2. Run the script.** Replace `<transaction-id>` in both remaining requests with the ID from step 1. The script can update the customer, but the global `Transaction` object is unavailable.

```http
POST /api/domain/odata/ExecuteScript
Content-Type: text/plain
Authorization: Bearer <access-token>
TransactionId: <transaction-id>

const customer = Domain.Crm.Sales.CustomersRepository.getById(
    "11111111-1111-4111-8111-111111111111");
if (customer === null)
    throw new Error("Customer not found.");

customer.Active = false;
console.log("Customer change pending.");
```

**3. End the transaction.** Send this request to discard the update, even if the script failed.

```http
POST /api/domain/odata/EndTransaction
Content-Type: application/json
Authorization: Bearer <access-token>
TransactionId: <transaction-id>

{ "commit": false }
```

To save the change after a successful script run, use `{"commit": true}` in step 3 instead. Confirm that `EndTransaction` succeeds before reporting that the change was saved.

[External transaction control](../../domain-api/operations/execute-script.md#external-transaction-control) applies to Domain changes. A rollback cannot undo external effects such as an email already sent.

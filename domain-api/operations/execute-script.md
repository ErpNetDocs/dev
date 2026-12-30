# ExecuteScript

> **Introduced in version:** `27.1.1.96`

@@name Domain API defines an `ExecuteScript` endpoint which can be used to execute JavaScript code directly in the domain context.

`ExecuteScript` is an **unbound OData action**, invoked via **HTTP POST**, whose request body contains **raw JavaScript source code**. The JavaScript runs in the current Domain transaction, with access to the Domain Model and the scripting APIs exposed by the application. It can read and modify domain data, subject to the caller's permissions. A standalone call does not implicitly commit changes.

This is one-off execution, not a stored script definition. To run an active `Systems.Core.Script` with declared JSON arguments and a result, use [Execute a managed script](execute-managed-script.md) instead.

The calling application must authenticate to the Domain API, and the instance needs the [X21 Advanced BPM license](../../scripting/concepts/security.md). Use the normal OAuth scopes needed for the script's data operations. Script execution does not require an additional OAuth scope.

---

## Endpoint

```http
POST /api/domain/odata/ExecuteScript
```

## Request body

**Required.**
The request body must contain **plain JavaScript source code**, encoded as UTF-8 text.

> [!WARNING]
> - The body is **not JSON**
> - There are **no parameters**
> - The entire request stream is interpreted as JavaScript
>
> If the body is empty or whitespace, the action fails.

## Example

```http
POST https://<your-instance>.my.erp.net/api/domain/odata/ExecuteScript
Content-Type: text/plain
Accept: application/json
Authorization: Bearer <access-token>

console.log('Starting script');

// Read at most ten active customers.
const customers = Domain.Crm.Sales.CustomersRepository.query({
    active: { equals: true }
}, { fetch: 10 });

console.log(`Fetched ${customers.Count} active customers.`);
```

## Transaction control from JavaScript

`ExecuteScript` never commits changes automatically. The `TransactionId` header determines who controls the transaction.

| Behavior | Standalone call | With `TransactionId` |
| --- | --- | --- |
| Read and modify Domain data | Yes, subject to permissions | Yes, subject to permissions |
| `Transaction.begin()` | Resets the current transaction | Unavailable |
| `Transaction.commit()` | Saves pending changes | Unavailable |
| `Transaction.rollback()` | Discards pending changes | Unavailable |
| Who decides whether to save changes? | The script | The caller, using `EndTransaction` |

### Standalone calls

Without a `TransactionId` header, the script runs in its own transaction. Call `Transaction.commit()` to save changes. Any changes still pending when the script finishes are discarded.

This example deactivates a customer and saves the change. Replace `<customer-id>` with an existing customer ID.

```js
const customer = Domain.Crm.Sales.CustomersRepository.getById("<customer-id>");
if (customer === null)
    throw new Error("Customer not found.");

customer.Active = false;
Transaction.commit();
```

`Transaction.begin()` rolls back pending changes in the current transaction. It does not open a nested transaction. Neither `begin()` nor `rollback()` can undo an earlier commit.

## External transaction control

To include a script in a [Domain API transaction](../data-manipulation/transactions.md), call `BeginTransaction` and pass the returned ID in the `TransactionId` header of `ExecuteScript`. The script can read and modify pending changes from earlier requests in that transaction.

**Only the caller can commit or roll back.** The global `Transaction` object is unavailable to the script. Calling any of its methods raises a JavaScript `ReferenceError` with the message `Transaction is not defined`.

The transaction stays open even if the script fails. Call `EndTransaction` with the same `TransactionId` and an explicit `commit` value.

- `{"commit": true}` saves all pending changes, including those from earlier requests.
- `{"commit": false}` discards all pending changes, including any made before a script error.

See [Run a script in an external transaction](../../scripting/examples/execute-script.md#run-a-script-in-an-external-transaction) for the complete request sequence.

> [!IMPORTANT]
> Rolling back a Domain transaction cannot undo external effects, such as an email already sent or an HTTP request to another service.

## Result

On success, the action returns a JSON object with execution metadata and captured console output.

**Example response for a request with `TransactionId`**

```json
{
  "ok": true,
  "sessionId": "f3b2c8a7...",
  "transactionId": "9d1a4e2c...",
  "durationMs": 37,
  "console": "Starting script\nFetched 10 active customers.\n"
}
```

**Fields**

- **ok** - Always `true` on success
- **sessionId** - Current session identifier
- **transactionId** - Current in-memory transaction identifier, if any
- **durationMs** - Script execution time in milliseconds
- **console** - Output collected from the global `console` object, if used

## Error handling

An empty request body, an uncaught JavaScript error, or a runtime limit violation produces an OData error response.

A script error does not undo an earlier standalone commit. If the script ran in an [external transaction](#external-transaction-control), call `EndTransaction` with `{"commit": false}` to discard all pending changes.

---

## Learn More

- [Developer scripting guide](../../scripting/index.md)
- [Scripting product overview](https://docs.erp.net/tech/advanced/scripting/index.html)
- [Advanced scripting examples](https://github.com/erpnet/JavaScriptExamples)

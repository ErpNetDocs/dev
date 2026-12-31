# ExecuteScript

> [!NOTE]
> The `ExecuteScript` action is available starting with ERP.net **27.1.1.96**. ERP.net **27.1.2.49** changes [transaction control](#external-transaction-control) and [console output](#result) and adds the optional [`allowExternalEffects` parameter](#external-effects).

@@name Domain API defines an `ExecuteScript` endpoint which can be used to execute JavaScript code directly in the domain context.

`ExecuteScript` is an **unbound OData action**, invoked via **HTTP POST**, whose request body contains **raw JavaScript source code**. The JavaScript runs in the current Domain transaction, with access to the Domain Model and the scripting APIs exposed by the application. It can read and modify domain data, subject to the caller's permissions. A standalone call does not implicitly commit changes.

This is one-off execution, not a stored script definition. To run an active `Systems.Core.Script` with declared JSON arguments and a result, use [Execute a managed script](execute-managed-script.md) instead.

The calling application must authenticate to the Domain API, and the instance needs the [X21 Advanced BPM license](../../scripting/concepts/security.md). Use the normal OAuth scopes needed for the script's data operations. Script execution does not require an additional OAuth scope.

---

## Endpoint

```http
POST /api/domain/odata/ExecuteScript
```

The optional [`allowExternalEffects`](#external-effects) query parameter defaults to `true`.

## Request body

Send the JavaScript source directly as UTF-8 text with `Content-Type: text/plain`. The entire body is treated as JavaScript. An empty or whitespace-only body produces an error.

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

> [!NOTE]
> Starting with ERP.net **27.1.2.49**, the `Transaction` object is unavailable to the script when you pass the `TransactionId` header. Only the caller can commit or roll back the transaction.

To include a script in a [Domain API transaction](../data-manipulation/transactions.md), call `BeginTransaction` and pass the returned ID in the `TransactionId` header of `ExecuteScript`. The script can read and modify pending changes from earlier requests in that transaction.

Calls to `Transaction.begin()`, `Transaction.commit()`, or `Transaction.rollback()` raise a JavaScript `ReferenceError` with the message `Transaction is not defined`.

The transaction stays open even if the script fails. Call `EndTransaction` with the same `TransactionId` and an explicit `commit` value.

- `{"commit": true}` saves all pending changes, including those from earlier requests.
- `{"commit": false}` discards all pending changes, including any made before a script error.

## External effects

> [!NOTE]
> ERP.net **27.1.2.49** introduces the optional `allowExternalEffects` query parameter. External effects remain enabled when you omit it.

Rolling back a transaction cannot recall an email or undo a request to another service. To suppress these operations while a script runs, set `allowExternalEffects=false` on the request.

```http
POST /api/domain/odata/ExecuteScript?allowExternalEffects=false
```

The setting applies to this call only, including business rules that run in the same transaction. The script can still read and modify Domain data.

| Operation | Behavior with `allowExternalEffects=false` |
| --- | --- |
| Email and webhooks | No emails or webhooks are sent. |
| Real-time notifications and warnings | Users receive no notifications or warnings. The script continues to run. |
| `Action.http.get()` and `Action.http.post()` | No request is sent. The script receives a simulated HTTP 200 response with `isSuccess` set to `true` and an empty body. |

Check that the [response body](../../scripting/action/api-reference.md#http-response) contains data before parsing it as JSON.

For a [preview with rollback](../../scripting/examples/execute-script.md#run-a-script-in-an-external-transaction), pass a `TransactionId` as well. This gives the caller control over the transaction. End it with `{"commit": false}` even if the script fails.

> [!IMPORTANT]
> `allowExternalEffects=false` does not prevent commits. A rollback discards only changes in the caller's transaction.

## Result

> [!NOTE]
> Starting with @@name **27.1.2.50**, successful responses include `statementsExecuted`, `allocatedBytes`, and `limits`.

Each response reports statistics and console output for one request, even when several requests share a `TransactionId`.

**Example response with `TransactionId`**

```json
{
  "ok": true,
  "sessionId": "f3b2c8a7...",
  "transactionId": "9d1a4e2c...",
  "durationMs": 150,
  "statementsExecuted": 3,
  "allocatedBytes": 846920,
  "limits": {
    "timeoutMs": 50000,
    "maxStatements": 5000000,
    "totalMemoryBytes": 2000000000
  },
  "console": "Starting script\nFetched 10 active customers.\n"
}
```

| Measurement | Corresponding limit | Default limit |
| --- | --- | ---: |
| Execution time (`durationMs`) | `limits.timeoutMs` | 50,000 ms (50 seconds) |
| JavaScript statements (`statementsExecuted`) | `limits.maxStatements` | 5,000,000 |
| Managed bytes allocated (`allocatedBytes`) | `limits.totalMemoryBytes` | 2,000,000,000 bytes (2 GB) |

`allocatedBytes` counts all managed allocations on the executing thread, including those made by @@name operations that the script calls. Memory freed during the request still counts, so the total can exceed peak memory usage. The value is `null` if allocation statistics are unavailable.

`ExecuteScript` has a single allocation limit. The separate [200 MB script limit](../../scripting/best-practices.md#javascript-memory-limits) applies only to stored JavaScript.

**Other response fields**

- `ok` is `true` on success.
- `sessionId` identifies the current session. `transactionId` identifies the current transaction, if any.
- `console` contains the output of this request, or `null` if the script logged nothing. Each `console.log()` call appends a newline. Output from a failed script is discarded.

## Error handling

Supply `allowExternalEffects` at most once, with a value of `true` or `false`. An invalid value or an empty request body produces an OData error before the script runs.

An uncaught JavaScript error or a runtime limit violation also produces an OData error response.

A script error does not undo an earlier standalone commit. If the script ran in an [external transaction](#external-transaction-control), call `EndTransaction` with `{"commit": false}` to discard all pending changes.

---

## Learn More

- [Developer scripting guide](../../scripting/index.md)
- [Scripting product overview](https://docs.erp.net/tech/advanced/scripting/index.html)
- [Advanced scripting examples](https://github.com/erpnet/JavaScriptExamples)

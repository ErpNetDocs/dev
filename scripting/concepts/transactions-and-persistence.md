# Transactions and persistence

Domain Model operations run in the Domain transaction associated with the script invocation. Creating, updating, deleting, or writing an attached file does not by itself commit that transaction.

| Feature | Who controls persistence? |
| --- | --- |
| User business rule | The operation that triggered the rule controls its transaction. |
| Calculated attribute | Do not use a value calculation as a commit mechanism. |
| `ExecuteScript` without `TransactionId` | The script must call `Transaction.commit()` to save changes. Any changes still pending when the script finishes are discarded. |
| `ExecuteScript` with `TransactionId` | The caller must use `EndTransaction` to commit or roll back, even if the script fails. |
| Managed script | The invoking transaction controls whether Domain changes persist. |

Compare [the two transaction modes](../../domain-api/operations/execute-script.md#transaction-control-from-javascript) or follow the [external transaction example](../examples/execute-script.md#run-a-script-in-an-external-transaction).

Rolling back a Domain transaction discards only changes made in that transaction. For example, [`Action.log` and `Action.error`](../action/index.md#logging-and-cancellation) save information messages separately. Use `console.log()` for output that should appear only in the `ExecuteScript` response.

To preview changes, you can also set [`allowExternalEffects=false`](../../domain-api/operations/execute-script.md#external-effects) on each `ExecuteScript` request. This optional parameter is available from ERP.net **27.1.2.49**. It suppresses emails, webhooks, real-time notifications, and outbound HTTP requests. The caller must still roll back the transaction to discard the changes.

## Commit a managed-script call

`Systems.Core.Script/Execute` does not commit Domain changes. For example, to persist a file created by the [XLSX report script](../examples/managed-scripts/files-and-documents.md#create-an-xlsx-report), first start a [Domain API transaction](../../domain-api/data-manipulation/transactions.md):

```http
POST /api/domain/odata/BeginTransaction
Content-Type: application/json
Authorization: Bearer <access-token>

{ "model": "common" }
```

Save the returned transaction ID. Pass it when invoking the script:

```http
POST /api/domain/odata/Systems_Core_Scripts(<script-id>)/Execute
Content-Type: application/json
Authorization: Bearer <access-token>
TransactionId: <transaction-id>

{ "arguments": { "folderId": "22222222-2222-4222-8222-222222222222", "count": 21 } }
```

If execution succeeds, commit the transaction:

```http
POST /api/domain/odata/EndTransaction
Content-Type: application/json
Authorization: Bearer <access-token>
TransactionId: <transaction-id>

{ "commit": true }
```

If execution fails, end the transaction with `{"commit": false}` instead. A returned file ID does not prove that the file has been persisted; the commit can still fail.

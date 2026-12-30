# Scripting APIs

JavaScript scripts can use selected ERP.net APIs without importing a package. Which context values are available depends on the feature that runs the script; see [Execution context](concepts/execution-context-and-results.md).

- [Domain Model](domain-model/index.md) provides entity repositories for lookup, queries, and changes.
- [Action](action/index.md) provides logging, cancellation, user/session information, HTTP operations, and file access. Individual helpers have context requirements; see its [API reference](action/api-reference.md).
- [Files SDK](files/index.md) lets you manage folders and attachments and edit [XLSX workbooks](files/xlsx.md) and [PDF documents](files/pdf.md) in a Domain transaction.

> [!NOTE]
> ERP.net **27.1.2.49** adds [grouping and aggregation](domain-model/grouping.md) to Domain repositories and [temporary files](files/temporary-files.md) to the Files SDK.

The [Shared patterns](examples/shared-patterns.md) page demonstrates reusable operations without assuming that `subject` or `args` exists in every script.

# Limitations and best practices

## Execution limits and access

Scripts run with the current invocation's Domain transaction and permissions, not unrestricted host access. They can use only the objects and host actions exposed to the scripting runtime. Do not confuse the `subject` of a business rule or calculated attribute with a managed script's `args`; see [Execution context](concepts/execution-context-and-results.md).

Execution limits depend on the feature and its host. A managed script may tighten platform limits for time, memory, source, input/output, and processed files with [execution settings](configuration/execution-settings.md), but cannot relax them. Large loops, unbounded queries, and oversized files may fail even when the script source is valid.

## JavaScript memory limits

> [!NOTE]
> Starting with @@name **27.1.2.50**, JavaScript in user business rules, calculated attributes, and managed scripts has separate limits for script and total allocations. Earlier versions counted all allocations toward a single **200 MB** limit.

| Where the script runs | Script allocations | Total allocations |
| --- | ---: | ---: |
| User business rule, calculated attribute, or managed script | 200 MB | 2 GB |
| [Domain API `ExecuteScript`](../domain-api/operations/execute-script.md#result) | No separate limit | 2 GB |

The limits apply per run and count all bytes allocated, even if the memory is freed during execution. The total includes the script's allocations.

## Data and transactions

- Filter Domain queries and specify a reasonable `fetch` limit. The scripting query interface is restricted; validate that a filter actually narrows the result. See [Query Domain entities](domain-model/queries.md).
- Return plain JSON-compatible values from managed scripts. Do not return live Domain entities or rely on their in-memory identity after the call.
- Domain create, update, delete, and Files SDK changes participate in the caller's transaction. They persist only when it commits. `Action.log()` and `Action.error()` commit their messages separately; external HTTP calls also cannot be rolled back with Domain data.
- Check `getById` and file lookups for `null` before using the result. Treat external IDs and names as untrusted input.

## Reliability and security

- Use `Action.log()` and `Action.error()` for useful operational diagnostics, but do not log tokens, credentials, or sensitive file contents.
- Use `Action.cancel()` when a rule must stop the operation. For a managed script, choose whether to throw an error or return a declared result; do not silently turn failures into success.
- Review stored and caller-supplied scripts before execution. Script execution follows ordinary Domain permissions; see [Security and permissions](concepts/security.md).
- Do not assume a script can access a host file system, import a package, or use a particular font. Use [Files SDK](files/index.md) for managed content and check document-layer requirements.

JavaScript is the only supported language for managed scripts. Other entry points can have legacy C# behavior; consult the specific entry point's documentation rather than copying a managed-script example into it unchanged.

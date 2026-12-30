---
title: Opening Files by URL
description: Build ERP.net Web Client links by file ID or folder path. Learn how to encode names and what users see when a file is missing or inaccessible.
---

# Opening Files by URL

A file URL opens the file's form in the @@name Web Client. Use the **file ID** to link to a specific file, even if someone renames or moves it. Use the **folder path** to open the file currently stored under a given name.

Replace `{webClientRoot}` with the Web Client site's URL, omitting the trailing slash. The examples use `https://example.my.erp.net/cl`. You can find the URL for your instance through [site auto-discovery](../building-apps/concepts/application-server-endpoints.md).

## By File ID

```text
{webClientRoot}/folders/Systems_Core_ObjectFiles({fileId})
```

Use the `Id` of the [Systems.Core.ObjectFiles](https://docs.erp.net/model/entities/Systems.Core.ObjectFiles.html) record as `{fileId}`. Put the GUID inside the parentheses, without quotes or braces.

```text
https://example.my.erp.net/cl/folders/Systems_Core_ObjectFiles(2e5b35be-4bdf-4dc5-8d75-d3c7524e4ae7)
```

This format also works for files attached directly to business records. If you create a file with the [Files SDK](../scripting/files/index.md), use `file.id` and open the link after the transaction commits.

## By Folder Path

```text
{webClientRoot}/folders/{folderPath}/{fileName}
```

Start `{folderPath}` with the top-level folder and include each subfolder down to the folder that owns the file. Use the full filename, including its extension, for `{fileName}`.

For example, the file `Café Sales.xlsx` in `Reports/April 2026` has the following URL.

```text
https://example.my.erp.net/cl/folders/Reports/April%202026/Caf%C3%A9%20Sales.xlsx
```

If the entire filename looks like a GUID or an OData ID, [open the file by its own ID](#by-file-id). The Web Client checks for identifiers before matching filenames.

### URL encoding

A path like `Reports/April-2026/Sales.xlsx` works as written. Names containing only ASCII letters, digits, or the characters `-`, `_`, `.`, and `~` need no encoding.

When generating links, we **strongly recommend encoding each folder name and the filename separately**. UTF-8 percent-encoding leaves simple names unchanged.

For example, a browser treats `#1.xlsx` in `Sales#1.xlsx` as a fragment and sends only `Sales` as the filename. Encoding `#` as `%23` preserves the full filename.

| Original name | Name in the URL |
| --- | --- |
| `Reports` | `Reports` |
| `April 2026` | `April%202026` |
| `Café Sales.xlsx` | `Caf%C3%A9%20Sales.xlsx` |
| `Sales#1.xlsx` | `Sales%231.xlsx` |
| `Growth 10%.xlsx` | `Growth%2010%25.xlsx` |
| `Final?.xlsx` | `Final%3F.xlsx` |

To build the example URL in JavaScript, call `encodeURIComponent` once on each original name, then join the encoded names with `/`. This keeps the folder separators intact.

```js
const webClientRoot = "https://example.my.erp.net/cl";
const names = ["Reports", "April 2026", "Café Sales.xlsx"];
const path = names.map(encodeURIComponent).join("/");
const url = `${webClientRoot}/folders/${path}`;
```

## Permissions and missing files

Sharing a link does not change who can view or edit the file.

If the file is missing or you don't have permission to open it, the Web Client opens the **Folders** landing page. You see the same page if a folder in the path is missing or inaccessible. For the corresponding Domain API response, see [Record not found](../domain-api/data-manipulation/error-handling.md#record-not-found).

For **path-based links**, a file takes precedence over a subfolder with the same name. For example, `Reports/Sales` opens the file when you can access both. If you can access only the subfolder, the link opens that folder instead.

| What you can access in `Reports` | What `Reports/Sales` opens |
| --- | --- |
| Both the `Sales` file and the `Sales` subfolder | The file |
| Only the `Sales` file | The file |
| Only the `Sales` subfolder | The subfolder |
| Neither | The **Folders** landing page |

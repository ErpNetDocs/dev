---
title: Temporary files
description: Create a temporary file, workbook, or PDF for the current ERP.net user, open it in the Web Client, and control when it expires.
---

# Temporary files

> [!NOTE]
> `Action.files.createTemporaryFile()` and the `createTemporary()` methods for XLSX and PDF are available starting with ERP.net **27.1.2.49**.

Use a temporary file for a report or export that the current user needs for a few days. @@name stores the file in the database and attaches it directly to the user. By default, the file expires after **seven days**.

## Create a file

This example creates a CSV export and sets it to expire after two days.

```js
const file = Action.files.createTemporaryFile({
    name: "Sales.csv",
    mediaType: "text/csv",
    content: "Product,Quantity\r\nNotebook,12\r\n",
    expiresInDays: 2
});
const fileId = file.id;
```

**Keep the file ID** to open the same export later. You get the ID immediately, but @@name saves the file to the database only when the [transaction commits](../concepts/transactions-and-persistence.md#commit-a-managed-script-call). Rolling back discards the file.

Only `name` is required.

| Option | What to supply |
| --- | --- |
| `name` | The filename, including the extension. |
| `content` | UTF-8 text or bytes. If omitted, the file starts empty. Use `file.writeText(text)` or `file.writeBytes(bytes)` to add content later. |
| `mediaType` | The file's media type, such as `"text/csv"`. |
| `expiresInDays` | A positive whole number of days from creation. Defaults to `7`. |
| `purposeCode` | A label of up to 32 characters, such as `"operator/report"`. Leave it blank or omit it to keep the purpose unset. |
| `notes` | Notes to store with the file. |

The SDK assigns the owner automatically and rejects `folder`, `folderId`, `entity`, `entityType`, and `entityId`. To choose a different owner, use [createFile](index.md#create-and-edit-files).

For workbooks and PDFs, the SDK generates the content and sets the media type for you.

- Create an [XLSX workbook](xlsx.md#create-a-temporary-workbook) with `Action.files.xlsx.createTemporary()`. Use `sheetName` to name the first worksheet and `workbook.file.id` to get the file ID.
- Create a [PDF document](pdf.md#create-a-temporary-pdf) with `Action.files.pdf.createTemporary()`. Get the file ID from `pdf.file.id`.

Call `save()` on the workbook or PDF after editing it, then commit the transaction.

## Open a file

In a script, use `Action.files.getFileById(fileId)` to reopen the file.

In the Web Client, use a [link by file ID](../../web-client/opening-files-by-url.md#by-file-id) because temporary files have no folder path (`file.folderId` is `null`).

> [!IMPORTANT]
> The Web Client path is configurable. Do not hardcode `/cl`.
>
> Use [site auto-discovery](../../building-apps/concepts/application-server-endpoints.md) (`GET https://{instance-host}/tools/auto-discovery`). Find the `WebSites` entry with `Type` set to `WebClient`. Use its `Url` without the trailing slash as `webClientRoot`.

```js
const url = `${webClientRoot}/folders/Systems_Core_ObjectFiles(${fileId})`;
```

Only the creator and administrators can open the file (`AccessPermission = Creator`). Sharing the link grants no additional access. Desktop search shows only files you have permission to open.

If you don't have the ID, you can **search by part of the filename**. Filenames are unique for each owner. If `Sales.csv` is already attached to your user account, @@name gives the next export a name such as `Sales(1).csv`. Searching for `Sales` finds both.

```js
const result = Action.files.find({
    type: "file",
    name: "Sales",
    limit: 20
});
```

`result.items` contains up to 20 matching files you can access, including permanent files and expired files awaiting cleanup.

Use a [Domain query](../domain-model/queries.md) to match the exact filename and filter by expiration time. This example returns up to 20 files named `Sales.csv`. It excludes permanent files and files that expired before the search.

```js
const matches = Domain.Systems.Core.ObjectFilesRepository.query({
    fileName: "Sales.csv",
    expirationTimeUtc: { greaterThanOrEqual: new Date() }
}, { fetch: 20 });

const ids = [];
for (const match of matches)
    ids.push(String(match.Id));
```

## Expiration and cleanup

The Files SDK sets `ObjectFiles.ExpirationTimeUtc` by adding `expiresInDays` to the creation time in UTC. For example, if you create `Sales.csv` on Monday at 10:00 UTC with `expiresInDays: 2`, it becomes eligible for deletion on Wednesday at 10:00 UTC.

The [Delete Expired Object Files](https://docs.erp.net/tech/advanced/jobs/J102225.html) job runs nightly by default. You can still open an expired file until the job deletes it. The job skips files without an expiration time, regardless of `purposeCode`.

# XLSX workbooks

Use `Action.files.xlsx` to create or edit an embedded `.xlsx` file. A new workbook starts with a `Sheet1` worksheet by default. Use `create` to choose a [file owner](index.md#create-and-edit-files) or `createTemporary` to generate a report for the current user. Supply `folderId` and `fileId` from your script's context where needed.

## Create a workbook

For example, create a workbook in an existing folder:

```js
const workbook = Action.files.xlsx.create({
    folderId,
    name: "SalesReport.xlsx"
});
const sheet = workbook.sheet("Sheet1");
sheet.setCell("A1", "Sales report");
sheet.setCell("A2", "Orders");
sheet.setCell("B2", 21);
workbook.addSheet("Summary").setCell("A1", true);

const fileId = workbook.file.id;
workbook.save();
workbook.close();
```

`xlsx.create` also accepts `folder`, `entity`, or `entityType` plus `entityId` instead of `folderId`. An optional `sheetName` sets the initial worksheet name. The file receives the XLSX media type automatically.

## Create a temporary workbook

> [!NOTE]
> `Action.files.xlsx.createTemporary()` is available starting with ERP.net **27.1.2.49**.

```js
const workbook = Action.files.xlsx.createTemporary({
    name: "Sales Report.xlsx",
    sheetName: "Sales",
    expiresInDays: 2
});
workbook.sheet("Sales").setCell("A1", "Sales report");
workbook.save();
const fileId = workbook.file.id;
workbook.close();
```

The workbook belongs to the current user and expires after two days. See [Temporary files](temporary-files.md) for access, cleanup, and how to open the report by ID.

## Read or modify an existing workbook

```js
const workbook = Action.files.xlsx.open(fileId);
const sheet = workbook.sheet("Sheet1");
const previous = sheet.getCell("B2");
sheet.setCell("B2", previous + 1);
workbook.save();
workbook.close();
```

Cells use A1 addresses. `getCell` returns a string, number, Boolean, or `null` for an empty cell. `setCell` accepts a string, finite number, Boolean, or `null` to clear a cell. A cached formula result can be read, but this API does **not** calculate formulas; date-formatted numeric values are returned as Excel serial numbers.

`save()` writes the workbook back to its attached file in the current transaction; it does not commit that transaction. `close()` releases it; closing an edited workbook without `save()` discards those edits. Creating a workbook already creates a valid initial file in that transaction, but later cell changes still need `save()`. The file must be embedded, have an `.xlsx` name, and fit the effective file-size limit. A managed script may declare `folderId` or `fileId` in its [parameter schema](../configuration/parameters.md), tighten the limit through [execution settings](../configuration/execution-settings.md), and return the saved file ID; see the [complete example](../examples/managed-scripts/files-and-documents.md#create-an-xlsx-report) and [commit sequence](../concepts/transactions-and-persistence.md#commit-a-managed-script-call).

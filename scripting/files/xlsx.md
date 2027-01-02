---
title: XLSX workbooks
description: Create and edit Excel workbooks in scripts. Read and write ranges, append rows, and format reports with the ERP.net Files SDK.
---

# XLSX workbooks

Use `Action.files.xlsx` to create or edit an embedded `.xlsx` file. For a single cell, use `getCell()` or `setCell()`. For a table, [read or write a range](#read-and-write-ranges) in one call.

## Create a workbook

To create a sales report in an existing folder, pass the folder's ID as `folderId`. Keep the returned `fileId` to reopen the report later.

```js
const workbook = Action.files.xlsx.create({
    folderId,
    name: "Sales Report.xlsx"
});
const sheet = workbook.sheet("Sheet1");
sheet.setCell("A1", "Sales report");
sheet.setCell("A2", "Orders");
sheet.setCell("B2", 21);

workbook.save();
const fileId = workbook.file.id;
workbook.close();
```

The first worksheet defaults to `Sheet1`. Choose a name with `sheetName` or add another sheet with `workbook.addSheet("Summary")` before saving.

You can also specify the [file owner](index.md#create-and-edit-files) with `folder`, `entity`, or the pair `entityType` and `entityId`. The SDK sets the XLSX media type automatically.

## Create a temporary workbook

> [!NOTE]
> `Action.files.xlsx.createTemporary()` is available starting with @@name **27.1.2.49**.

This report belongs to the current user and expires after two days.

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

See [Temporary files](temporary-files.md) for access, cleanup, and how to open the report by ID.

## Read or modify an existing workbook

Use the `fileId` from the first example to change the order count in `B2` from 21 to 22.

```js
const workbook = Action.files.xlsx.open(fileId);
const sheet = workbook.sheet("Sheet1");
const previous = sheet.getCell("B2");
sheet.setCell("B2", previous + 1);
workbook.save();
workbook.close();
```

## Read and write ranges

> [!NOTE]
> Starting with @@name **27.1.2.52**, scripts can read and write cell ranges, append rows, and [format reports](#format-a-report).

A range is a rectangle of cells. The SDK represents it as a JavaScript array of rows, with one value per cell. The examples below use `sheet` from an open workbook.

To **write a table**, pass only the starting cell and the rows to `setRange()`. The three rows and three columns below fill `A1:C3`.

```js
sheet.setRange("A1", [
    ["Product", "Quantity", "Unit price"],
    ["Notebook", 10, 5.50],
    ["Pencil", 20, 0.75]
]);
```

To **read the data rows**, give `getRange()` both corners of the range. Starting at `A2` skips the header. Access each value as `rows[row][column]`, with both indexes starting at zero.

```js
const rows = sheet.getRange("A2:C3");
const product = rows[0][0];  // "Notebook" (A2)
const price = rows[1][2];    // 0.75 (C3)
```

To **add rows** without tracking the row number, use `appendRows()`. It starts in column A below the last row with data, or at `A1` on an empty sheet. Here it fills `A4:C5`.

```js
sheet.appendRows([
    ["Pen", 15, 1.25],
    ["Eraser", 30, 0.50]
]);
```

To **clear the data** and keep the header, call `sheet.clearRange("A2:C5")`. This clears the contents of those cells and preserves their formatting.

### Cell values

`setRange()` and `appendRows()` require at least one cell. Every row must have the same length. In a merged range, only the top-left cell can hold a value.

| Value | How the SDK handles it |
| --- | --- |
| Text, numbers and Booleans | Single cells and ranges accept strings, finite numbers and Booleans. A string starting with `=` stays text. |
| Empty cells | Reading an empty cell returns `null`. Writing `null` clears the value and keeps the formatting. |
| Dates | Use a JavaScript `Date` with `setRange()` or `appendRows()`. Range reads return recognized dates as UTC `Date` objects. For a number formatted as a date, `getCell()` returns the Excel serial number. |

### Find the used range

The **used range** is the smallest rectangle that contains all the data on a worksheet. Empty cells with formatting alone do not extend it.

Use `getUsedRangeAddress()` to check the size before reading the values with `getUsedRange()`. Suppose only `B3` and `D8` contain data.

```js
const address = sheet.getUsedRangeAddress();  // "B3:D8"
const data = sheet.getUsedRange();            // 6 rows by 3 columns
```

Here, `data[0][0]` is the value in `B3`, and the empty cells between `B3` and `D8` are `null`.

On an empty sheet, `getUsedRangeAddress()` returns `null` and `getUsedRange()` returns `[]`.

### Range limits

The limit is **200,000 cells per call**, including empty cells. It applies to `getRange()`, `getUsedRange()`, `setRange()`, `appendRows()`, `clearRange()`, and `setFormat()`.

`A1:T10000` reaches the limit with 10,000 rows and 20 columns. For larger sheets, check the address with `getUsedRangeAddress()` and read smaller batches such as `A1:T1000` and `A1001:T2000`.

> [!IMPORTANT]
> [Memory limits](../best-practices.md#javascript-memory-limits) apply to the entire script run. Each batch counts toward the same limit. A smaller range can still exceed it if the sheet contains a lot of text or formatting.

## Format a report

This example creates a temporary price list. The header stays visible as you scroll. Each column has a filter button, and prices show two decimal places.

```js
const workbook = Action.files.xlsx.createTemporary({ name: "Price List.xlsx" });
const sheet = workbook.sheet("Sheet1");

sheet.setRange("A1", [
    ["Product", "Unit price"],
    ["Notebook", 5.50],
    ["Pencil", 0.75]
]);

sheet.setFormat("A1:B1", {
    bold: true,
    backgroundColor: "#24527A",
    fontColor: "#FFFFFF"
});
sheet.setFormat("B2:B3", { numberFormat: "#,##0.00" });
sheet.autoFitColumns("A:B");
sheet.freezeRows(1);
sheet.setAutoFilter("A1:B3");

workbook.save();
const fileId = workbook.file.id;
workbook.close();
```

| Method | What to specify |
| --- | --- |
| `setFormat(address, options)` | Set only the properties you want to change. Use a Boolean for `bold`, `#RRGGBB` colors for `backgroundColor` and `fontColor`, and an Excel format code for `numberFormat`. |
| `autoFitColumns("A:B")` | Pass a column (`"A"`) or a span (`"A:B"`). The SDK estimates each width from the longest value and leaves empty columns unchanged. |
| `freezeRows(1)` | Pass the number of rows to keep visible at the top. Use `0` to unfreeze them. |
| `setAutoFilter("A1:B3")` | Include the header and data rows. The range cannot overlap an Excel table. Clear any active filter before changing the range. |

## Save changes

Creating a workbook adds an initial file to the current transaction. Call `save()` to write your edits to that file. `close()` discards any unsaved edits.

The file persists only when the [transaction commits](../concepts/transactions-and-persistence.md#commit-a-managed-script-call).

When opening a workbook, both the file and its uncompressed contents must fit the file-size limit. Managed scripts can lower this limit in [execution settings](../configuration/execution-settings.md). See the [managed script example](../examples/managed-scripts/files-and-documents.md#create-an-xlsx-report) for passing a folder ID and returning the saved file ID.

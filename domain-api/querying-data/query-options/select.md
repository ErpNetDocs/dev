# **$select** query option

Use the [OData `$select` query option](https://www.odata.org/getting-started/basic-tutorial/#select) to choose which fields the Domain API returns for each record. Separate the field names with commas.

For example, this request returns the code and name of up to two product types. In these examples, `~/` stands for the [Domain API service root](../url-components.md).

```text
GET ~/General_Products_ProductTypes?$top=2&$select=Code,Name
```

The first item in this example contains `Code`, `Name`, and the `@odata.id` annotation that identifies the record.

```json
{
    "@odata.id": "General_Products_ProductTypes(c696c660-9aa4-4fe5-a396-126af4101792)",
    "Code": "001",
    "Name": {
        "EN": "Stock item"
    }
}
```

To get the ID as a separate field, include `Id` in the list, as in `$select=Id,Code,Name`.

## Default attributes

If you omit `$select` or use `$select=*` on its own, the Domain API returns the default fields for the entity type. These include system attributes and references. For example, a product includes its `PartNumber` and a reference to its `ProductType`.

The default fields exclude [stored attributes (custom properties)](../../common-tasks/stored-attributes.md), [user-defined calculated attributes](../../common-tasks/calculated-attributes.md), and child collections.

To retrieve the default fields for the same product types, omit `$select`.

```text
GET ~/General_Products_ProductTypes?$top=2
```

The response now includes fields such as `IsShipped` and `IsStocked`.

```json
{
    "@odata.context": "https://example-server.com/example-db/api/domain/odata/$metadata#General_Products_ProductTypes",
    "value": [
        {
            "@odata.id": "General_Products_ProductTypes(c696c660-9aa4-4fe5-a396-126af4101792)",
            "Id": "c696c660-9aa4-4fe5-a396-126af4101792",
            "IsDefault": false,
            "IsFixedAsset": false,
            "IsServiceActivityService": false,
            "IsServiced": true,
            "IsShipped": true,
            "IsStocked": true,
            "LotAutoCreation": true,
            "Code": "001",
            "Name": {
                "EN": "Stock item"
            }
        },
        {
            "@odata.id": "General_Products_ProductTypes(880b0c31-a9ef-4a3c-a0e7-13d39aa57464)",
            "Id": "880b0c31-a9ef-4a3c-a0e7-13d39aa57464",
            "IsDefault": false,
            "IsFixedAsset": false,
            "IsServiceActivityService": false,
            "IsServiced": false,
            "IsShipped": false,
            "IsStocked": false,
            "LotAutoCreation": false,
            "Code": "002",
            "Name": {
                "EN": "Service"
            }
        }
    ]
}
```

## Select individual attributes

Use the exact field names from your [instance model](../../common-tasks/discover-model.md). For example, if products have a stored attribute with the code `color` and a calculated attribute named `Margin`, you can request both alongside the part number.

```text
GET ~/General_Products_Products?$top=2&$select=PartNumber,CustomProperty_color,CalculatedAttribute_Margin
```

## The **default** $select keyword

Use the ERP.net keyword `default` to keep the default fields and add specific attributes. This request returns the default product fields plus the color and margin.

```text
GET ~/General_Products_Products?$top=2&$select=default,CustomProperty_color,CalculatedAttribute_Margin
```

> [!NOTE]
> Combining `*` with a field name can cause that field to be omitted. Use `default` in these combinations.

## $expand

Use `$expand` to include a related record and a nested `$select` to choose its fields. For example, this request returns each product's part number and the code and name of its product type.

```text
GET ~/General_Products_Products?$top=2&$select=PartNumber&$expand=ProductType($select=Code,Name)
```

The outer `$select` applies to the product. The expanded `ProductType` is included even though only `PartNumber` appears in the outer list.

## Select attribute groups

Use `customproperties` to select all custom properties or `calculatedattributes` to select all user-defined calculated attributes on an entity type. Like `default`, these ERP.net keywords are case-insensitive and also work inside `$expand` in a nested `$select`.

```text
GET ~/General_Products_Products?$top=2&$select=default,customproperties,calculatedattributes
```

The response lists each field under its usual name, such as `CustomProperty_color` or `CalculatedAttribute_Margin`. To avoid evaluating every calculation for each record, select only the ones you need by name.

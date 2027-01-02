# **propertysets** query option

> [!NOTE]
> `propertysets` is available starting with ERP.net **27.1.2.52**.

Use `propertysets` to request all custom properties, all user-defined calculated attributes, or the default properties of an entity. Combine it with [`$select`](select.md) to include individual properties by name. If you omit `$select`, the Domain API adds the requested sets to the entity's default properties.

This request returns each customer's `Id`, all custom properties, and all user-defined calculated attributes. In these examples, `~/` stands for the [Domain API service root](../url-components.md).

```text
GET ~/Crm_Sales_Customers?$top=2&$select=Id&propertysets=customproperties,calculatedattributes
```

On an instance with a custom property `Color` and a calculated attribute `Label`, one item in the response looks like this. Each property keeps its usual API name and value format.

```json
{
    "@odata.id": "Crm_Sales_Customers(79f3f74e-098a-4d91-9714-c4f845c2dc62)",
    "Id": "79f3f74e-098a-4d91-9714-c4f845c2dc62",
    "CalculatedAttribute_Label": "Customer N1",
    "CustomProperty_Color": {
        "Value": "Blue"
    }
}
```

## Available sets

`propertysets` is a Domain API extension. Write it without a leading `$`. Separate set names with commas or repeat the option. The option name and set names are case-insensitive. If you request a property both by name and through a set, it appears only once.

| Set | Properties added |
|-----|------------------|
| `default` | The entity's [default attributes and references](select.md#default-attributes). |
| `customproperties` | All [stored attributes](../../common-tasks/stored-attributes.md) with names starting with `CustomProperty_`. |
| `calculatedattributes` | All [user-defined calculated attributes](../../common-tasks/calculated-attributes.md) with names starting with `CalculatedAttribute_`. |

If you need only a few calculations, [select them by name](select.md#select-individual-attributes) to avoid evaluating every calculation for every record.

## Combine with $select

These examples show how `$select` changes the result for `Crm_Sales_Customers`. The table omits OData annotations such as `@odata.id`.

| Query options | Properties returned for each customer |
|---------------|---------------------------------------|
| `$select=Id` | Only `Id` |
| `$select=Id&propertysets=customproperties` | `Id` and all custom properties |
| `propertysets=customproperties` | All default properties and all custom properties |
| `$select=CalculatedAttribute_Label&propertysets=default` | All default properties and the `Label` calculation |

Using `$select=*` has the same effect as omitting `$select`. The last example is equivalent to `$select=DEFAULT,CalculatedAttribute_Label`.

## Add properties to expanded records

Keep `propertysets` in the main query string, outside the `$expand` parentheses. A set name on its own applies to the root records. To apply it to a related record, prefix it with the path from `$expand`. Use `/` between path segments.

### Add custom properties to the customer

```text
GET ~/Crm_Sales_SalesOrders?$top=2&$select=Id&$expand=Customer($select=Id)&propertysets=Customer/customproperties
```

The order contains its `Id` and the expanded `Customer`. The customer contains its own `Id` and all its custom properties. Change `$expand=Customer($select=Id)` to `$expand=Customer` to include the customer's other default properties too.

### Select different sets for orders and products

```text
GET ~/Crm_Sales_SalesOrders?$top=2&$select=Id&$expand=Lines($select=Id;$expand=Product($select=PartNumber))&propertysets=customproperties,Lines/Product/calculatedattributes
```

- Each **order** includes `Id`, all custom properties, and the expanded `Lines` collection.
- Each **line** includes `Id` and the expanded `Product`.
- Each **product** includes `PartNumber` and all user-defined calculated attributes.

## Selection rules

- Use a valid set name for every entry. The API rejects unknown names and empty entries such as `propertysets=default,`.
- Expand each step of the path inline. For example, `Customer/customproperties` requires `$expand=Customer`. The API rejects `$expand=Customer/$ref` with this set because it returns only a link.
- For grouped results, list individual properties in [`expandgroup`](../grouping.md#expandgroup), for example `expandgroup=Customer($select=Id,CustomProperty_Color)`. `propertysets` applies to entity results and their `$expand` paths.

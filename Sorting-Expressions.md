Endpoints that accept a `sort` parameter to shape the response expect the parameter's value to be in a certain DSL. This article defines that DSL.

### Format

`sort=PrimaryFieldToSort.SortDirection,SecondaryFieldToSort.SortDirection,...`

### Details

- Sorting directives are comma-separated
- Sorting directives are applied in the specified order
- The sort direction is optional
  - Allowed directions are `asc` and `desc`
  - Default sort direction is `asc`

### Samples

```
sort=ListPrice   // Sorts by ListPrice ascending
sort=ListPrice.desc  // Sorts by ListPrice descending
sort=ListingDate.asc,ListPrice.desc // Sorts first by ListingDate ascending, then by ListPrice descending
```
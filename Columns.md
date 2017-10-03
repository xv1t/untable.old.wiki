Columns is a array ob objects in the `cols` key of options
```javascript
var options = {
  cols: [
    { /* column */ },
    { /* column */ },
    { /* column */ },
    { /* column */ },
    { /* column */ }
 ]
};

$('selector').untable( options );
```

# Main column properties
```javascript
{
  field   : 'name',
  label   : 'Name',
  type    : 'string', //default 'string'
  align   : 'left',   // 'center', 'right',
  width   : 200,      //default 200
  editable: true,
  visible : true,
}
```
# Data types
Default `type` of column is `string`

Default sizes of types

Data type | width | align | control element `editable`| readonly   cell
----------|-------|-------|---------------------------|----------
default   | 200   | left  | `<input type="text">`     | plain text
string    |       |       |                           | plain text
integer   | 100   | right | `<input type="number">`   | plain text
boolean   |       | center| `<input type="checkbox">` |`<input type="checkbox" disabled>`
unselect  |       |       | `[unselect object]`       | plain text

# Editable column
For editing data in the column set the property `editable` to `true`. Defaultly `editable` is `false`.

If column is editable, then is in the table cell adds a control `<input>` elements;

In the `readonly` mode, all cells in the column are simply text without control element, except `boolean` type. 

# Primary key
Default primary key of the object is `id`. But you can change in the `options.primaryKey`.
Primary key in the object is STRONGLY REQUIRED for working of `untable` component.

# Data field
Example JSON response
```javascript
{
  data: [
    {id: 1, name: 'Soros', disabled: false},
    {id: 2, name: 'Krecket', disabled: false},
    {id: 3, name: 'Moncheel', disabled: false},
    {id: 4, name: 'Koopche', disabled: true}
  ]
}
```

# Filtering options
Default `filter` is `true`
```javascript
{
  filter : true, // if false, then column has no filter autofilter field,
  filterModel: undefined, //One deep object property
  filterField: undefined, //real field name for remote query
}
```

```javascript
cols = [
  {
    label: 'Name',
    field: 'name',
    type : 'string'
  },
  {
    label: 'Old',
    field: 'old',
    type : 'integer'
  }
];
```
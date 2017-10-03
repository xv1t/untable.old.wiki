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

Data type | width | align | control                
----------|-------|-------|-----------------------------
default   | 200   | left  | `<input type="text">`
string    |       |       |  
integer   | 100   | right | `<input type="number">`
boolean   |       | center| `<input type="checkbox">`
unselect  |       |       | `[unselect object]`

# Editable column
For editing data in the column set the property `editable` to `true`. Defaultly `editable` is `false`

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
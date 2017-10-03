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
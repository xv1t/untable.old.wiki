# Idea
Online edit information in the table style with full edit GUI way

# Requirements
`jQuery`, `Bootstrap Twitter 4`

# Installation
link to you page `jquery.untable.js` and `jquery.untable.css` files

# Example usage
Put in the page `div` block
```html
<div id="mytable1"></div>
```
In the JS code
```javascript
$(function(){
  var options = {
{
  'cols': [
    { field: 'name', editable: true },
    { field: 'disabled', type: 'boolean' },
    { field: 'old', type: 'integer', editable: true },
    { field: 'born', type: 'date', editable: true },
  ]
}
    rest: {
      url: '/myapp/controller/rest/',
      data: {
        order: 'name'
      }
    }
  };
  $('#mytable1').untable(options);
})
```
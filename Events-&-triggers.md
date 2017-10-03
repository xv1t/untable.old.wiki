Triggers schema
```javascript
 var TRIGGER = {
        AFTER: {
            CREATE: 'untable.after.create',
            READ  : 'untable.after.read',
            UPDATE: 'untable.after.update',
            DELETE: 'untable.after.delete',
            UNDO  : 'untable.after.undo',
            CHANGE: 'untable.after.change',
            FETCH : 'untable.after.fetch',
            SAVE  : 'untable.after.save',
            ROW   : 'untable.after.row',
        },
        BEFORE: {
            CREATE: 'untable.before.create',
            READ  : 'untable.before.read',
            UPDATE: 'untable.before.update',
            DELETE: 'untable.before.delete',     
            UNDO  : 'untable.before.undo',
            FETCH : 'untable.before.fetch',
            SAVE  : 'untable.before.save',
            ROW   : 'untable.before.row'

        },
        ERROR: {
            CREATE: 'untable.error.create',
            READ  : 'untable.error.read',
            UPDATE: 'untable.error.update',
            DELETE: 'untable.error.delete',
            FETCH : 'untable.error.fetch',
        }, 
        CANCEL: {
            DELETE: 'untable.cancel.delete'
        },
        ROW: {
            DBLCLICK: 'untable.row.dblclick',
            SELECT  : 'untable.row.select'
        },
            MODIFIED    : 'untable.modified',
            UNMODIFIED  : 'untable.unmodified',
            FOCUS       : 'untable.focus',
            BLUR        : 'untable.blur',
            CLEAR       : 'untable.clear',
            CHOOSE      : 'untable.choose' //<--choose row in the lookup mode
  };
```
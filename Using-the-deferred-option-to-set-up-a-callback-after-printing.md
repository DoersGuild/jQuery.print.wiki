jQuery.print has the [`deferred` option](https://github.com/DoersGuild/jQuery.print#deferred) where you can pass a [jQuery `Deferred` object](https://api.jquery.com/jQuery.Deferred/) with multiple [callback functions attached](https://api.jquery.com/deferred.done/), which is always [resolved](https://api.jquery.com/deferred.resolve/) after the actual printing has been triggered.

## Example:

```js
jQuery(function($) {
    'use strict';
    var myCallBack = function() {
        console.log('printing complete - first callback');
    }, mySecondCallBack = function() {
        console.log('printing has been completed - second callback');
    };
    $('#myElement').print({
        deferred: $.Deferred().done(myCallBack, mySecondCallBack)
    });
});
```
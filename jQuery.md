# jQuery
**jQuery** is a JavaScript library designed to simplify HTML DOM tree traversal and manipulation, as well as event handling, CSS animation, and Ajax.

### AJAX
#### Sample Ajax call

```
var request = $.ajax({
url: "script.php",
method: "POST",
data: { id : menuId },s
dataType: "application/json"
});

request.done(function( msg ) {
alert("Done");
});

request.fail(function( jqXHR, textStatus ) {
alert( "Request failed: " + textStatus );
});

````

#### Corresponding cURL call:
```
curl -X POST \
  http://script.php/ \
  -H 'content-type: application/json' \
  -d '{"id":"menuId"}'
````

If you need to run some javascript code when the page is loaded for a certain view, you can add a ```script``` tag in the EJS file.
Example follow for the ```show``` view:

```
<% include ../_crud/show.ejs %>

< script>
	_crud_documentReady = function(){

	// your code here will be called on load (see _crud.js for more)

	}
</script>

```
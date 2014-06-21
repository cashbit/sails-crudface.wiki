### customIdentity

In the controller you can specify ```module.exports.customIdentity``` if you want to name the controller ```person``` but use the ```user``` model:

```
module.exports.customIdentity = "user";
```
### getFilter

If specified in the controller, this function is called before searching for records/object in the ```index``` view.
Example:

```
module.exports.getFilter = function(req,res,cb){
	cb(null,{group:"b2b"}) ;
};
```
The record presented in the ```index``` view will have "group === 'b2b'".
If you want to return an error use the first parameter in the callback function as in the nodejs standard.

### beforeCreate

If specified in the controller, this function is called before saving the new object in memory.

```
module.exports.beforeCreate = function(req,res,newObj,cb){
	newObj.group = "b2b" ;
	cb() ;
} ;
```

### beforeIndex
If specified in the controller, this function is called for each record will be listed in the ```index``` view.
You can modify the record and then call cb([err]).

```
module.exports.beforeIndex = function(req,res,record,cb){
	record._crudConfig.canShow = false ;
	record._crudConfig.canDelete = false ;
	record._crudConfig.canEdit = false ;
	record._crudConfig.gotoUrl = '/proposal/show/'+record.id
} ;
```
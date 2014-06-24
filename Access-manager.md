**In Alpha from version 0.2.1**

With "Access manager" you can manage access and rights for users on single records.

Records visibility is often based on users grouping by business lines, markets, products category, geographical areas and roles such as marketing, sales, after sales and so on.

Not all the groups can access same records in a model, not all roles can manage this records in the same way: some roles can list record, others can add records, others can edit and others can delete.

So, because every application can have it's own scenario, we need to write down some rules and some lines of code to apply this rules.

With "Access manager" we aim to let each developer to have a different (if needed) access scenario for each application.

So we don't try to realize a one-fits-for-all tool.

With "Access manager" you gain a way to:
- define your business logics and centralize the code and the rules
- intercept the events triggered on creation and listing of records

With Sails comes the possibility to centralize code in the Services folder.
So you can write a Service exporting the following methods:

```
// Called when the user click "Save" in the "new" view
module.exports.beforeCreate = function(req,res,newObj,cb){
 ...
} ;

// Called before finding records for the index view
module.exports.getFilter = function(req,res,cb){
 ...
};

// Called for each record extracted in the index view
module.exports.beforeIndex = function(req,res,record,cb){
 ...
} ;

// Called before show a record with REST:<controllername>/show/<id>
module.exports.beforeShow = function(req,res,record,cb){
 ...
 // throw an error to prevent showing the record
 cb(new Error("user cannot see this record"));
} ;

// Called before showing a record for update and before updating the record
module.exports.beforeUpdate = function(req,res,actualRecord,newValues,cb){
 ...
 // throw an error to prevent record editing
 cb(new Error("user cannot edit this record"));
} ;

// Called before deleting a record
module.exports.beforeDelete = function(req,res,record,cb){
 ...
 // throw an error to prevent record deletion
 cb(new Error("user cannot delete this record"));
} ;
```

and declare the service name in the ```accessManager``` property in the ```crudconfig``` file.

So each controller can use the same or different services to manage the user rights.

Lets see an example:

ContactCrudConfig.js
```
{
    "prettyName"  : "Contact",

    "fieldsConfig": [
        {"name": "firstname", "ines": "ines", "type": "text"},
        {"name": "lastname", "ines": "ines", "type": "text"},
        {"name": "email", "ines": "nes", "type": "text"},
        {"name": "phone", "ines": "nes", "type": "text"},
        {"name": "birthdate", "ines":"nes", "type": "date"}
    ],

    "accessManager" : "myAccessManager"
}
```

myAccessManager.js (in the service folder)

```
module.exports.beforeCreate = function(req,res,newObj,cb){
 newObj.userGroup = req.session.User.group ;
} ;

module.exports.getFilter = function(req,res,cb){
 cb(null,{userGroup:req.session.User.group});
};

module.exports.beforeIndex = function(req,res,record,cb){
 record._crudConfig.canEdit = false ;
 if (
     req.session.User.role === 'marketing' 
     &&
     req.target.controller === 'contact'
     &&
     req.session.User.userGroup === record.userGroup
    ){
    record._crudConfig.canEdit = true ; 
 }
 cb(); 
} ;
```

From the example you can see that:

1. For each new record we copy the property ```userGroup``` from the User to the new record.
2. When the record well be showed, we will filter the record by ```userGroup```
3. For each record, we check if the user has the role that can edit the record (only if the record belongs to the same user group)

#### record._crudConfig object

In this property for each record we can set the flags the index view will use to show the buttons for each record: show, edit, delete.
The default record._crudConfig structure is:

```
record._crudConfig = {
   canShow : true,
   canEdit : true,
   canDelete : true
}
```
### How can i write the most of my application and activate the Access Manager later ?

This question came out when i want to develop the application and decide later the access policy.
Normally you should edit the crudconfig file for every controller where you want to add the access manager.
If you have a lot of controllers you can skip the step of adding the "accessManager" property in each controller.
This is possible because "by default" the controller search for a default access manager service called "sails-crudface-accessmanager".

So, when you decide to activate the access manager feature for your application the only need you have to do is to create a "sails-crudface-accessmanager.js" file in the service folder and fill it with the above methods.

From this moment every controller in the application will try to execute the exported methods of the sails-crudface-accessmanager service when the user will access the corresponding index view.

So you can declare some standard access logics in the sails-crudface-accessmanager service and declare other particular logics in other services you will declare in the ```accessManager``` property for some particular controllers.


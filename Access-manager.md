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
module.exports.beforeCreate = function(req,res,newObj,cb){
 ...
} ;

module.exports.getFilter = function(req,res,cb){
 ...
};

module.exports.beforeIndex = function(req,res,record,cb){
 ...
} ;
```

and declare the service name in the ```accessManager``` property in the ```crudconfig``` file.

So each controller can use the same or different services to manage the user rights.

Lets see an example:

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

}
```
## First example: Contact management view

Place you may want to create a view for a contact management model with the fields:

- firstname
- lastname
- phone
- email

#### 1. Generating model and controller

The first requirement is to have a model and a controller, so we will call the model: "contact", use this command:

```
sails generate contact

// in sails 0.10+
sails generate api contact


```

#### 2. Edit the controller

Open the ```ContactController.js``` file you can find in the ```api/controllers``` folder of the sails project, replace the generated javascript with the line:

```
module.exports = require("sails-crudface").init(module,__dirname) ;
```

#### 3. Create the "crud" configuration file

In the ```api/controllers``` folder create a new file named: ```ContactCrudConfig.js```.

This is the place where ```sails-crudface``` will search for the view configuration.

Set the new file content with:

```
{
    "prettyName"  : "Contact",

    "fieldsConfig": [
        {"name": "firstname", "ines": "ines", "type": "text"},
        {"name": "lastname", "ines": "ines", "type": "text"},
        {"name": "email", "ines": "nes", "type": "text"},
        {"name": "phone", "ines": "nes", "type": "text"},
        {"name": "birthdate", "ines":"nes", "type": "date"}
    ]
}
```

#### 4. Create the contact view folder

In order to display the user interface the module needs a view folder with the same name of the model.
So copy the ```_crudtemplate``` folder in the ```contact``` in the ```view``` folder of your project.

#### 5. Run your sails project

```sails lift```

#### 6. Visit the contact view

Open the browser at [```http://localhost:1337/contact```](http://localhost:1337/contact)

Enjoy !!

## Complete example

In the ```example``` folder you can find a complete example you can use for a starting point.
The example presents a Contact model/controller and a Customer model/controller, with a relationship contact->Customer and can be used for a starting point for a complete application.
The example can work in a complete sails setup with all the [Installation](#install) steps completed.

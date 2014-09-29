sails-crudface
==============

**A [sails](https://github.com/balderdashy/sails) node module for "systematic" scrud interface generation with MVC architecture.**

If you want sails generate views on the fly for your models, you can use this module and create a configuration file describing the fields and the layout you need for every controller/model.

Often for data entry is not needed complexity but simplicity.
Also, writing the code for the view part of the MVC architecture is a repetitive task, because you may want a standard layout for toolbars, buttons, lists, and so on.

sails-crudface automates the task of creating the user interface for search and entry of data.

The resulting user interface is plain and responsive HTML with [jQuery](http://jquery.com/download/) and [Bootstrap](http://getbootstrap.com/getting-started/#download)

Sails it's an MVC realtime framework for web application development, please visit the [official site](http://sailsjs.org/) for more.

#### REST Approach

The url schema is [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) based, so we have the following possible default implementation for the API:

```
http://<host>:<port>/<controller>[/<operation>][/<id>]
```

Where ```host``` is the host name where sails is running at ```port``` and ```controller``` is the name of the controller/model where the data will be managed and stored.

For example: ```http://localhost:1337/contact```, will show the list of contact stored in the contact table/collection (depending on the DB engine you are using).

```Operation``` can be one of the following:

- ```index```: (implicit) shows al the contacts
- ```new```: presents the view to add a new contact
- ```show```: presents the view to display one specificied contact by ```id```
- ```edit```: presents the view to edit one specified contact by ```id```
- ```config```: sends back to client the controller configuration

Example for index: ```http://localhost:1337/contact/```

Example for new: ```http://localhost:1337/contact/new```

Example for show: ```http://localhost:1337/contact/show/52fa26c7322e9fe034000027```

Example for edit: ```http://localhost:1337/contact/edit/52fa26c7322e9fe034000027```

Example for config: ```http://localhost:1337/contact/config```

It works both with SQL and NOSQL database adapters.

#### Supported field types

- text
- date
- button group
- dropdown (with or without relationship)
- checkbox
- textarea
- button

#### Form component layout

You can specify a layout for the components (rows and cols) or let the components flow vertically from the top of the page.
The layout is responsive, mobile first. It's based on the "[Bootstrap grid system](http://getbootstrap.com/css/#grid)", so you can decide for each row, the position and the size of each component.


#### Localization

The components labels are localizeable using the standard i18n in sails, see ```config/locales/_README.md``` to understand how it works, but in short: for each component label, you can specify a localized version.
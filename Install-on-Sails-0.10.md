First of all, you need an existing sails project ([see here if you want to create a new sailsjs project](http://sailsjs.org/#!getStarted)).

```
sails new mytestproject
```

Go to the sails project folder and install the module with npm:

```
npm install sails-crudface
```

The following steps are needed to add the necessary assets to your sails project:

- Update the ```view/layout.ejs``` file in order to load jQuery.js, bootstrap and _crud.js
```
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<!-- Latest compiled and minified CSS -->
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">
<!-- Optional theme -->
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap-theme.min.css">
<!-- Latest compiled and minified JavaScript -->
<script src="//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/js/bootstrap.min.js"></script>
<!-- Latest compiled and minified JavaScript -->
<script src="/js/_crud.js"></script>
```

> Be careful not to put the links between
>` <!--SCRIPTS-->`
>` <!--SCRIPTS END-->`
> or they will be overwritten.
> Source: http://stackoverflow.com/questions/24478006/jquery-is-not-loaded-from-cdn-in-layout-ejs-in-sails-js

- Add the ```bootstrap form helpers``` ([download](http://bootstrapformhelpers.com/)) (free version it's OK) -- I didn't apply this step.
- Copy files from the components. Is that the "right" way?
```
$ cp -R node_modules/sails-crudface/components/_crud views/.
$ cp -R node_modules/sails-crudface/components/_crudtemplate views/.
$ cp node_modules/sails-crudface/components/_crud.js assets/js/
```
- FileUploads controller and model: in order to manage not only text, date and number fields but file attachments too, you need to:
```
$ sails generate model Fileuploads
$ cp node_modules/sails-crudface/components/FileuploadsController.js api/controllers/
$ mkdir views/fileuploads
$ cp node_modules/sails-crudface/components/attachments.ejs views/fileuploads/
```

We are planning to automate the whole installation process in future versions.
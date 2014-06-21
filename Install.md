## [Install](id:install)
First of all, you need an existing sails project ([see here if you want to create a new sailsjs project](http://sailsjs.org/#!getStarted)), **beware: use the --linker option creating the new project**).

```
sails new mytestproject --linker
```

Go to the sails project folder and install the module with npm:

```
npm install sails-crudface
```

The following steps are needed to add the necessary assets to your sails project:

1. Install [jQuery](http://jquery.com/download/) and add the ```'linker/js/jquery.js',``` line in the ```Gruntfile.js``` after the ```'linker/js/app.js',``` line.
2. Goto the ```components``` folder in ```node_modules/sails-crudface```
2. Copy the ```_crud.js``` file in the ```assets/js``` folder of your sails project
3. Add the ```bootstrap``` CSS ([download](http://getbootstrap.com/getting-started/#download)), copy all the sobfolders (js,fonts,style in the ```assets/linker```)
4. Add the ```bootstrap form helpers``` ([download](http://bootstrapformhelpers.com/)) (free version it's OK)
3. Update the ```view/layout.ejs``` file in order to load jQuery.js and _crud.js
3. The module contains two sub-folders:```_crud``` and ```_crudtemplates```, **copy both subfolders** in the ```view``` folder of your sails project.
4. FileUploads controller and model: in order to manage not only text, date and number fields but file attachments too, you need to:
	1. copy the FileuploadsController.js file in the ```api/controllers``` folder
	2. generate the Fileuploads model with:```sails generate model Fileuploads```
	3. copy the attachment.ejs view in the folder ```views/fileuploads``` (you have to create this new folder)
	
We are planning to automate the whole installation process in future versions.
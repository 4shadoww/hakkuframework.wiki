##### Step by step guide to create new module
* open Hakku
* write command "new module (module's name)"
* if everything goes fine, and module doesn't exist already you should get this message "module (module's name).py created to modules folder, done"
* now you can load up your module, and start editing it

##### Editing module

After opening your module in text editor it should look like this:

        #        Copyright (C) 2015 Noa-Emil Nissinen (4shadoww)

	from core.messages import *
	from collections import OrderedDict

	conf = {
		"name": "module_name", # Module's name (should be same as file name)
		"version": "1.0", # Module version
		"shortdesc": "none", # Short description
		"github": "none", # Author's github
		"author": "none", # Author
		"email": "none", # Email
		"initdate": "none", # Initial date
		"lastmod": "none", # Last modification
		"apisupport": False, # Api support
		"needroot": 1, # Alert user if root permissions not available (remove variable below if root permissions not needed)
		"dependencies": [None] # Remove this if your module doesn't have any dependencies
	}

	# List of the variables
	variables = OrderedDict((
		("option1", ["none1", "description1"]),
		("option2", ["none2", "description2"]),
	))

	# Additional help notes
	help_notes = "help notes"

	# Additional notes to options
	option_notes = "option note"

	# Custom commands (remove this if you will not use custom commands)
	customcommands = {
		"example": "example command"
	}

	# Simple changelog
	changelog = "Version 1.0:\nrelease"

	# Run function
	def run():
		print(variables)
		printInfo("you have successfully created module")

	# Just example of custom command "example" (remove this function below)
	def example(args):
		print(args)

Next you should remove everything what your module doesn't need. For example this module doesn't need root permissions, dependencies, additional notes, custom commands.

	#        Copyright (C) 2015 Noa-Emil Nissinen (4shadoww)

	from core.messages import *
	from collections import OrderedDict

	conf = {
		"name": "module_name", # Module's name (should be same as file name)
		"version": "1.0", # Module version
		"shortdesc": "none", # Short description
		"github": "none", # Author's github
		"author": "none", # Author
		"email": "none", # Email
		"initdate": "none", # Initial date
		"lastmod": "none", # Last modification
		"apisupport": False, # Api support
	}

	# List of the variables
	variables = OrderedDict((
		("option1", ["none1", "description1"]),
		("option2", ["none2", "description2"]),
	))

	# Simple changelog
	changelog = "Version 1.0:\nrelease"

	# Run function
	def run():
		print(variables)
		printInfo("you have successfully created module")

Then you should write down details to conf dictionary:
   
	 conf = {
		"name": "module_name", # Module's name (should be same as file name)
		"version": "1.0", # Module version
		"shortdesc": "none", # Short description
		"github": "none", # Author's github
		"author": "none", # Author
		"email": "none", # Email
		"initdate": "none", # Initial date
		"lastmod": "none", # Last modification
		"apisupport": False, # Api support
	 }

And set up variables aka options:

	# List of the variables
	variables = OrderedDict((
		("option1", ["none1", "description1"]),
		("option2", ["none2", "description2"]),
	))

Then you're ready to start writing your module.

**Note** don't use **print()** to print some messages. Use Hakku's built in function to do that. More info at [module documentation](https://github.com/4shadoww/hakkuframework/wiki/Module-documentation#messages).

**Tips:**
* **reload** command can be used to reimport module so you don't have restart whole framework every time when you make change to code.

* If you do want to add your module to database, that can be done by running command **redb** while module is loaded up. So you don't have to add it manually to the xml.

* File paths should **always** be absolute, or if you want to use relative path then you should use absolute paths to create it.

Next you should look at [module documentation](https://github.com/4shadoww/hakkuproject/wiki/Module-documentation).
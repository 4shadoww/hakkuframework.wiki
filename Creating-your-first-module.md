##### Step by step guide to create new module
* open µSploit
* write command "new module (module's name)"
* if everything goes fine, and module doesn't exist already you should get this message "module (module's name).py created to modules folder, done"
* now you can find your module from modules folder, and start editing it

     note: you have to restart µSploit to use module

##### Editing module

Default module does look like this:

        #        Copyright (C) 2015 Noa-Emil Nissinen (4shadoww)
	import sys
	from core import colors
	from collections import OrderedDict

	# Info about module
	# Module's name (must be same as file name)
	#name = "module_name"
	# Module version
	version = "1.0"
	# Description
	desc = "modules_description"
	# Creator's github
	github = "mygithub"
	# Creator's name
	createdby = "creators_name"
	# Email
	email = "creators@email.com"
	# Alert user if root permissions not available (remove variable below if root permissions not needed)
	needroot = 1

	# List of the variables
	variables = OrderedDict((
	('option1', 'none1'),
	('option2', 'none2'),
	))

	# Description for the variables
	vdesc = [
	'description1',
	'description2',
	]

	# Help for custom commands (remove if you will not use custom commands)
	mhelp = OrderedDict((
	('example', 'help'),
	))

	# Additional help notes
	help_notes = "help notes"

	# Additional notes to options
	option_notes = 'option note'

	# Custom commands (remove this if you will not use custom commands)
	customcommands = (
	'example'
	)

	# Used with custom commands (remove this if are not using custom commands)
	termial = None

	# Simple changelog
	changelog = "Version 1.0:\nrelease"

	def run():
	    # Run
	    print(variables)

	# Just example of custom command "example" (remove this function below)
	def example():
	    print(terminal)

You will not need everything what this module does right have now. So basic module should look like this:

        #        Copyright (C) 2015 Noa-Emil Nissinen (4shadoww)
	import sys
	from core import colors
	from collections import OrderedDict

	# Info about module
	# Module's name (must be same as file name)
	#name = "module_name"
	# Module version
	version = "1.0"
	# Description
	desc = "modules_description"
	# Creator's github
	github = "mygithub"
	# Creator's name
	createdby = "creators_name"
	# Email
	email = "creators@email.com"

	# List of the variables
	variables = OrderedDict((
	('option1', 'none1'),
	('option2', 'none2'),
	))

	# Description for the variables
	vdesc = [
	'description1',
	'description2',
	]

	# Simple changelog
	changelog = "Version 1.0:\nrelease"

	def run():
	    # Run
	    print(variables)

And of course you can remove comments if you want.

This is basic info about the module that you should change at beginning.

	# Info about module
	# Module's name (must be same as file name)
	#name = "module_name"
	# Module version
	version = "1.0"
	# Description
	desc = "modules_description"
	# Creator's github
	github = "mygithub"
	# Creator's name
	createdby = "creators_name"
	# Email
	email = "creators@email.com"

Congratulations! You have created your first µSploit module!

Then we have ordered dictionary what holds variables and their values.

        # List of the variables
	variables = OrderedDict((
	('option1', 'none1'),
	('option2', 'none2'),
	))

And list of variable's descriptions.

	# Description for the variables
	vdesc = [
	'description1',
	'description2',
	]

And in this part we have simple change log.

	# Simple changelog
	changelog = "Version 1.0:\nrelease"

Lastly here is run function that will be called when you run command "run".

	def run():
	    # Run
	    print(variables)

So they were basics about µSploit module.

Next you should look at [module documentation](https://github.com/4shadoww/usploit/wiki/Module-documentation).
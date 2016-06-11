##### Step by step guide to create new module
* open µSploit
* write command "new module (module's name)"
* if everything goes fine, and module doesn't exist already you should get this message "module (module's name).py created to modules folder, done"
* now you can find your module from modules folder, and start editing it

     note: you have to restart µSploit to use module

##### Editing module

Default module does look like this:

	import sys
	from core import bcolors
	from collections import OrderedDict

	#info about module
	#modules name (must be same as filename)
	modulename = "(module's name)"
	#module version
	version = "1.0"
	#description
	desc = "modules_description"
	#creator's github
	github = "mygithub"
	#created by (creators name)
	createdby = "creators_name"
	#email
	email = "creators@email.com"
	#alert user if root permissions not available (remove variable below if root permissions needed)
	needroot = 1

	#list of variables
	variables = OrderedDict((
	('option1', 'none1'),
	('option2', 'none2'),
	))

	#description for variables
	vdesc = [
	'description1',
	'description2',
	]

	#help for customcommands (remove if you will not use customcommands)
	mhelp = OrderedDict((
	('example', 'help'),
	))

	#additional help notes
	help_notes = "help notes"

	#additional notes to options
	option_notes = 'option note'

	#custom commands (remove this if you will not use custom commands)
	customcommands = (
	'example'
	)

	#used with custom commands (remove this if you will not use custom commands)
	termial = None

	#simple changelog
	changelog = "Version 1.0:\nrelease"

	def run():
		#run
		print(variables)

	#just example of custom command "example" (remove this function below)
	def example():
		print(terminal)

You will not need everything what this module does have now. So basic module should look like this:

	import sys
	from core import bcolors
	from collections import OrderedDict

	#info about module
	#modules name (must be same as filename)
	modulename = "(module's name)"
	#module version
	version = "1.0"
	#description
	desc = "modules_description"
	#creator's github
	github = "mygithub"
	#created by (creators name)
	createdby = "creators_name"
	#email
	email = "creators@email.com"


	#list of variables
	variables = OrderedDict((
	('option1', 'none1'),
	('option2', 'none2'),
	))

	#description for variables
	vdesc = [
	'description1',
	'description2',
	]
	#simple changelog
        changelog = "Version 1.0:\nrelease"

	def run():
		#run
		print(variables)

And of course you can remove comments if you want.

This is basic info about module what you should change at beginning.

	#info about module
	#modules name (must be same as filename)
	modulename = "(module's name)"
	#module version
	version = "1.0"
	#description
	desc = "modules_description"
	#creator's github
	github = "mygithub"
	#created by (creators name)
	createdby = "creators_name"
	#email
	email = "creators@email.com"

Congratulations! You have created you first µSploit module!

Then we have ordered dictionary what holds variables and their values.

	#list of variables
	variables = OrderedDict((
	('option1', 'none1'),
	('option2', 'none2'),
	))

And list of variable's descriptions.

	#description for variables
	vdesc = [
	'description1',
	'description2',
	]

And in this part we have simple change log.

        #simple changelog
        changelog = "Version 1.0:\nrelease"

Run function will be called when you run command "run".

	def run():
		#run
		print(variables)

So they were basics about µSploit module.

Next you should look at [module documentation](https://github.com/4shadoww/usploit/wiki/Module-documentation).
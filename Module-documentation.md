On this page will be documentation about µSploit framework features what can be used on your modules.

#### Basic commands

Here is few commands that can be useful when you are developing your module.
***
##### new module
This command creates new module

usage:

When you do not have any modules loaded write "new module module's name"
***
##### reload
This command reloads your module so you do not have to restart µSploit.

usage:

When you have loaded your module you can just write "reload" and hit enter, but when you do not have any modules loaded write "reload module's name".
***
##### check module
Checks does basic variables and functions exist on your module.

usage:

When you do not have any modules loaded write "check module module's name"
***
##### debug
This command is used to debug custom command functions when you will get "unknown command" error even when your custom command does exist. So debug command will print traceback.

usage:

When you have loaded your module write "debug function's name" 
***

#### µSploit Framework features


##### Text colors
You can print texts with colors. 

You does have to import bcolors module like this:

	from core import bcolors

bcolors is imported by default when you create new module.

Here is example how you print colors.
So this doesn't have colors.

	print("hello world")

Here is example how you print "hello world" with color blue.

	print(bcolors.OKBLUE+"hello world"+bcolors.END)

In this part we will print blue color:

	bcolors.OKBLUE

And here we will tell color ends here:

	bcolors.END

It is very important to end color.

Here is table of colors:

	HEADER		=	purple
	OKBLUE		=	blue
	OKGREEN		=	green
	CYAN		=	cyan
	YEL    		=	yellow
	WARNING 	=	red
	END 		=	white
	BOLD 		=	bold text
	UNDERLINE	=	under line

If some color is not listed in the bcolors module what you need feel free to add it.
***
##### Custom commands

When you create new module it will have these variables:

	customcommands = (
	'example'
	)
	
	mhelp = OrderedDict((
	('example', 'help'),
	))

	terminal = None

And these variables are needed for custom commands.

This variable triggers "example" function.
So when you write to terminal "example" then function "example" will be called.

	customcommands = (
	'example'
	)

This variables information will be printed to help list when you run command "help".

        mhelp = OrderedDict((
	('example', 'just example'),
	))

This variable will hold information about what you have written to terminal.

	terminal = None

For example if i will now run our custom command "example run" then terminal's value is "example run", and function "example" will be called.
***

##### Hello message
If you want to print some message when module loads you can do it using "message" variable.

Just add this variable:

	message = "hello world"
***
##### Needroot warning

If your module needs root permissions then you should add this variable:

	needroot = 1

Then if µSploit doesn't have root permissions user will be alerted.
***
##### Set variable automatically function
µSploit does have core module called "setvar" at core folder, and setvar module does have function that changes modules variables.
That function is called "setvar".
setvar module is not imported by default so you have to do it:

	from core.setvar import setvar

And here is example how you must call this function:

	setvar('variable', 'value')
***
##### Alert sound(beep)
First import alert module like this:

	from core.alert import alert

Then you can call this function.

	alert('message')

When you call this µSploit will start making beep sound, and will loop it until user ends it.
***
##### get path
You do have to import this:

	from core import getpath

This function is used to get tools path.

	getpath.tools()


This function is used to get conf path.

	getpath.conf()
	
Example usage:
	
	from core import getpath	

	print(getpath.tools())
***
extrenal tools
extrenal tools should be placed to "core/tools"

python librarys
python libs should be placed to "core/libs"

config files
config files should be placed to "core/conf"
***
##### Scapy
µSploit does include scapy so you don't have to install it.
Scapy can be imported like this.

	from scapy.all import *
***
##### Modules database
When your module is ready then you should add it to "core/modules_database.py" like this to right category:

	#modules name  modules description
	('module', 'module description'),

And when you run command "show modules" then you should see your module in the list.
***
##### init function
init function will be executed if it exist.
So init function can be used to initialize module.

Example:

    def init():
        print('hello world')
***
##### PrettyTable
µSploit Framework does include PrettyTable and that can be imported from core.

    from core import PrettyTable

For more documentation about PrettyTable [here](https://code.google.com/archive/p/prettytable/).
***
##### Error and success messages
If you need to print error messages with red color you can do it with messages module.

    from core.messages import *

Usage:

    printerror('something went wrong')

Output will be like this:

    error: something went wrong

And if you need to print success message with green color do it like this:

    printsuccess('scan completed')

Output will be like this:

    [*] scan completed

You can also add one new line before message.

    printsuccess('\nscan completed')
    printerror('\nsomething went wrong')





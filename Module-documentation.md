On this page will be documentation about Hakku framework features what can be used on your modules.

#### Basic commands

Here is few commands that can be useful when you are developing your module.
***
##### new module
This command creates new module

usage:

When you do not have any modules loaded write "new module (module's name)"
***
##### reload
This command reloads your module so you do not have to restart whole framework.

usage:

When you do have loaded your module you can just write "reload" and hit enter, but when you do not have any modules loaded write "reload (module's name)".
***
##### check module
Checks does basic variables and functions exist on your module.

usage:

When you do not have any modules loaded write "check module (module's name)"
***
##### redb
Add module to database.

usage:
When module is loaded run command "redb"
***

#### Hakku Framework features

##### Messages
In Hakku Framework you shouldn't use **print()** to print messages like "starting attack", "error: file not found", "please wait...", etc. For **uniform** interface you should use Hakku's built in functions to do that. These functions are import by default when you create new module.

List of functions:
* printInfo() -> used to print "neutral messages"
* printWarning() -> used to print warnings
* printError() -> used to print errors
* printSuccess() -> used to print success

These functions does have optional arguments **start** and **end**.

**start** argument holds information what will be printed after whole message by default nothing will be printed before message.

**end** argument holds information what will be printed before message by default new line will be printed.

And if you don't remember how optional arguments works in python here is little example:

    printInfo("hello", start="\n", end="")

***

##### Text colors
You can print texts with colors. 

You do have to import colors module like this:

	from core import colors

Here is example how you print colors.
So this doesn't have colors.

	print("hello world")

Here is example how you print "hello world" with color blue.

	print(colors.blue+"hello world"+colors.end)

In this part we will print blue color:

	colors.blue

And here color ends:

	colors.end

It is very important to end color.

Here is list of colors:

	purple
	blue
	green
	cyan
	yellow
	red
	end
	bold (bold text)
	uline (underline)

If some color is not listed in the colors module what you need. Feel free to add it.
***
##### Custom commands

When you create new module it will have this variable:

	customcommands = {
		"example": "example command"
	}

Basically this variable holds description for "example" command and it triggers "example" command.

Your custom command function should always have this variable for arguments:

    def example(args):

If you don't have it then error will be raised. And if its name is not "args" then it will not pass test.
***

##### Hello message
If you want to print some message when module loads you can do it using "message" variable.

Just add this variable:

	message = "hello world"
***
##### Needroot warning

If your module needs root permissions then you should add this variable:

	needroot = 1

Then if Hakku doesn't have root permissions user will be alerted.
***
##### Set variable automatically function
Hakku does have core module called "setvar" at core folder, and setvar module does have function that changes module's variables.
That function is called "setvar".
setvar module is not imported by default so you have to do it:

	from core.setvar import *

And here is example how you must call this function:

	setvar('variable', 'value', variables)
***
##### get path

This is very important module. Every time when you mess with Hakku Framework's path then you should use this module.
You do have to import this:

	from core import getpath

These functions returns always absolute path
Here is list of functions:
* main() (hakku framework's path)
* main_module() (__main__ module path)
* modules()
* core()
* lib()
* tools()
* conf()
* tmp()
* scripts()
* db()

Example usage:
	
	from core import getpath	

	print(getpath.tools())
***
external tools to "core/tools"

python libraries to "core/lib"

config files to "core/conf"

databases to "core/db"

temporary files to "core/tmp"

***
##### Scapy
Hakku does include scapy so you don't have to install it.
Scapy can be imported like this.

	from scapy.all import *
***
##### Modules database
When your module is ready then you should add it to "core/module_database.xml" like this to right category
Hakku does have **redb** command that makes it automatically.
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
Hakku Framework does include PrettyTable and that can be imported from core.

    import PrettyTable

For more documentation about PrettyTable [here](https://code.google.com/archive/p/prettytable/).
***




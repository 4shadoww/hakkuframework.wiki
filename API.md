Hakku Framework does have simple python API, that can be used to run commands. Module must support API if you want some data back from module when you execute it. Note that API is on very early stages and it may be unstable, and lot of changes can be done.

Here is example how you can use API:

    from hakku import api # Import api

    hakku = api.Hakkuapi(False) # Create hakku object
    hakku.loadModule("zip_cracker") # Load modulke zip_cracker
    hakku.setVariable("file", "hakku/core/tmp/test.zip") # Set target zip file
    print(hakku.runModule()) # Print results

When you create hakku object you must give argument True or False. And that means do you allow the framework to print anything. When you use API to scripts you may want to set it True, and when you use the API to communicate your program with Hakku you may want to set it False.

#### API reference

* **loadModule(module)** (load module)
* **unloadModule(module)** (unload module)
* **setVariable(variable, value)** (change option's value)
* **runModule() (run module)**
* **customCommand(customcommand)** (run module's custom command)
* **runCommand(command)** (run any command)

#### Exceptions

Here is list exceptions that API will raise if something goes wrong.
* **ModuleNotFound** (module not found)
* **VariableError** (module's variable not found)
* **ApiNotSupported** (will be raised when you load module that doesn't support API)

When API faces some unexpected error then it will print exception's traceback. That may be changed in next release.

#### Modules
Module returns some kind of information. When it faces error it will return string that includes "[err]" in it.
Successes doesn't have any rules yet what they will return.



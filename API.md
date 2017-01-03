Hakku Framework does have simple python API, that can be used to run commands. Module must support API if you want some data back from module when you execute it. Note: API is highly experimental, and lot of changes can be done.

Here is example how you can use API:
```python
from hakku import api # Import api

hakku = api.Hakkuapi(False) # Create hakku object
hakku.loadModule("zip_cracker") # Load modulke zip_cracker
hakku.setVariable("file", "hakku/core/tmp/test.zip") # Set target zip file
print(hakku.runModule()) # Print results
```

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

#### Modules
##### Errors
When module faces error it will return ModuleError object.

Example code to check did module face error:
```python
from hakku import api
hakku = api.Hakkuapi(False)
hakku.loadModule("test")
answer = hakku.runModule()
if hakku.ModuleError: # Check did module face error
	print (answer.error) # Print error code
```

Here is example how to return error from module:

```python
return ModuleError("error")
```

##### Successes
Successes doesn't have any rules yet what they will return.
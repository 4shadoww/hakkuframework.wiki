### Basic scripting guide
Here is two interfaces that can be used for scripting. The simpler one is called script i/o and more advanced one is just API. If you decide to use script i/o you can only run Hakku Framework's commands and nothing more. But if you use API you can do whatever you want with python. In this page will be documentation about script i/o.

script i/o basically will execute commands from script file.

Here is simple example from script file:

    use test
    show options
    set value 2
    run
    make exit

So this script does load module test, show options, set variable "value" to 2, runs module, exits.

As you can see script i/o is very simple.

And how you can run this script?

You can do it simply by adding -s argument and scripts name like this:

     ./hakku -s test


All scripts should be located to "core/scripts", and all scripts should have ".hfs" extension.
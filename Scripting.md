### Basic scripting guide
µSploit does include scripting feature.
Scripting is basically that µSploit will execute commands from script file.

Here is simple example from script file:

    use test
    show options
    set value 2
    run
    make exit

So this script does load module test, show options, set variable "value" to 2, runs module, exits.

As you can see scripting is very simple.

And how you can run this script?

You can do it simply by adding -s argument and scripts name like this:

     ./usploit -s test

Now µSploit will load test script and execute it.

All scripts should be located to "core/scripts", and all scripts should have ".usf" extension.
Building a command-line tool for an npm package requires the following -

1. An npm package
2. A script that serves as a program for the command-line tool. These types of scripts contain _hashbang for Node.js scripts_ and are generally kept in the `bin` folder of an npm package.
3. An entry in the `bin` key of a `package.json` that maps a command name to the program script. This entry specifies by what command the program will be invoked from the command line.

## Building a command line tool with EasyCli

### CLI program
As shown in the above examples, a CLI "program" is represented by a class that contains one or more methods that are invoked automatically from the command-line interface. 

This class inherits the core functionality from the base `Program` class and looks like following - 

```javascript
// class representing sample program
class SampleProgram extends Program { }
```

#### The "main" method and the command methods
These are the `class` methods that are invoked automatically based on how the CLI program is configured.  

The **main method**, is used when commands are disabled. By default, it is the `main()` method but can be changed to any name using _Program Settings_.

When "commands" are enabled, easy-cli by default, treats all methods ending with "Command" suffix as the command methods and invoke them as per the requested command.

```javascript
// class representing sample program
class SampleProgram extends Program { 
    mySampleCommand(){}
}
```
Command name in the above example is `my-sample

<!--
Commands
to do

Parameters
EasyCli maps and passes the _non-option arguments_ (supplied from the command line) to the main method as per the _parameters_ declared in the method signature.

Options
to do
-->
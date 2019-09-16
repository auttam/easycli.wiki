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

<!--

### Class methods
--
accepts command line arguments as parameters and options. accepts command line arguments as parameters and options.
--
The **main method**, is the method that is called directly when cli is invoked from the command line. EasyCli maps and passes the _non-option arguments_ (supplied from the command line) to the main method as per the _parameters_ declared in the method signature.

For example the _arg1_ and _arg2_ arguments shown in following example -
```
node ./hello-world arg1 arg2 arg3
```
will be passed to the main method as `param1` and `param2`-
```javascript
main(param1, param2) { }
```
As there are no matching parameter for 3rd argument arg3, it will be treated as unknown parameter.

#### Special parameters `$params` and `$options`
The main method (or the command methods) may accept 2 special parameters called `$params` and `$options` parameters that contain both known and unknown arguments supplied from the cli. 

**Known** arguments are the ones that are identified using internal (auto-generated) or external configuration. Whereas **unknown** are the unidentified arguments.

```javascript
main(param1, param2, $params, $options) {
    console.log($params.param1)   // same as param1
    console.log($params.param2)   // same as param2
    console.log($params.$unknown) // array of unknown params
 }
```
Both `$params`, `$options` contains identified arguments as their own properties. All unidentified arguments are stored as `$unknown` property.


```javascript
#!/usr/bin/env node
const Program = require('@auttam/easycli').Program

// declares program
class MyCli extends Program {

    // entry point 
    main() { }
}

// runs program
Program.run(new MyCli())
```
The `main()` method will be called automatically when above program is invoked.

EasyCli also supports program commands (not enabled by default) where the first _non-option_ argument is treated as the command of the cli program. 

When commands are enabled, easy-cli will treat _read_ as the `read` command in the following example -

```
my-cli read ./my_spec.js
```

 
##### Running the program

The program can be tested locally by running the following command -

```
node ./bin/hello-world [arguments]
```

where _arguments_ is the list of arguments the program accepts.

To test globally, update the `bin` field of package.json as shown below and install the package globally. See [npm docs](https://docs.npmjs.com/cli/install) for more information.

`package.json`
```
{
    "bin":{
        "hello-world" : "bin/hello-world"
    }
}
```

Try following commands (assuming package is installed globally) -

`hello-world`

output:
```
Hello World!
```

`hello-world "good morning!"`

output:
```
good morning!
```

`hello-world --help`

output:
```
Hello World v1.0.0

Usage: hello-world <message>

Parameters:

   message

Other usage:

   hello-world --help, -h      To view help
   hello-world --version, -v   To view help
```
-->
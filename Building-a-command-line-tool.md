Building a command-line tool for an npm package requires the following -

1. An npm package
2. A script that serves as a program for the command-line tool. These types of scripts contain _hashbang for Node.js scripts_ and are generally kept in the `bin` folder of an npm package.
3. An entry in the `bin` key of a `package.json` that maps a command name to the program script. This entry specifies by what command the program will be invoked from the command line.

## Building a command-line tool with EasyCli
As mentioned above, building a CLI tool requires a script containing the code that represents the program of the CLI. In EasyCli, this program is represented by a JavaScirpt Class which inherits from base `Program` class and contains methods that represent the commands that the CLI can accept.

### Creating an executable script with a program
To create an executable script, create a file `index.js` with following contents - 
```javascript
#!/usr/bin/env node
const Program = require('@auttam/easycli').Program

// a class representing the cli program
class SampleProgram extends Program {}

// runs the program
Program.run(new SampleProgram())
```
The above examples show an executable script that has 3 types of code
1. _hashbang for Node.js scripts_,
2. a class for the sample program and,
3. a statement that creates an instance of the program class and runs it

#### default program options `--help` and `--version`
A program created with EasyCli accepts 2 options by default - `-h` or `--help` and `-v` or `--version`. (see [Program Settings](https://github.com/auttam/easycli/wiki/Program-Setting) page to know how to disable default options)

**Getting CLI help** -
```
node ./index.js -h
```
```
Sample Program v1.0.0

Usage: sample-program

Other usage:

   sample-program --help, -h      To view help
   sample-program --version, -v   To view help
```
**Getting CLI version info** -
```
node ./index.js -v
```
```
Sample Program v1.0.0
```
See [CLI Configuration](https://github.com/auttam/easycli/wiki/CLI-Configuration) page to know how to change auto-generated name and version.

### Program methods
The Program methods are the `class` methods that are automatically called when the CLI  is invoked from the command-line.

EasyCli supports 2 types of programs -

1. a program that performs a single main operation and,
2. a program that performs multiple operations each identified and invoked by a command of the program

Based on how a CLI program is configured to operate, there can be a single `main()` method performing a single main operation of the program or one or more command methods denoting different operations the program supports.

Following is an example of using main method:

```javascript
#!/usr/bin/env node
const Program = require('@auttam/easycli').Program

// a class representing the cli program
class SampleProgram extends Program {
    // main method
    main(){
        console.log('hello-world')
    }
}

// runs the program
Program.run(new SampleProgram())
```
Running the program now will print 'hello-world' to the 
```
node ./index

#expected output
hello-world
```

#### Command methods
A program can be enabled to perform different operations based on the invoked commands from the command-line interface.
Commands, the program accepts, can be configured using the _command configuration object_, a _command decorator_ or by defining a method that has a name ending with 'Command' suffix.

The following example shows how to configure a command by using a command method name convention.
Create or update `index.js` file with the following content -

```javascript
#!/usr/bin/env node
const Program = require('@auttam/easycli').Program

// setting to enable program commands
Program.settings({
    enableCommands: true
})

// represents the CLI program
class DemoCommands extends Program {
    // method called when 'test' command is requested
    testCommand() {
        console.log('This is a test command');
    }

}

// Running the program
Program.run(new DemoCommands())

```
Test the command by running the above script as following -
```
node ./index test

#expected output
This is a test command
```

**Note**: When running in command-mode, the first _non-option_ argument supplied from the command-line is treated as the command name of the CLI program. 

<!--

### Command-line Arguments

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
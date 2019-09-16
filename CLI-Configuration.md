
Though easy-cli generates the configuration initially, it allows adding more and/or replace the existing configuration before running the program. Almost any configuration can be changed except `methodName` of the auto-generated commands and `propName` of the auto-generated parameters 

Following are the details of configurations for Program, Command, Params and Options. 

### Program Configuration

```javascript
{
    /** all fields are optional */

    /** name of the cli tool e.g. Http Server */
    "name": "string",

    /** name to match "bin" key of package.json */
    "binaryName": "string", 

    /** help text for the command line tool */
    "help": "string",

    /** version number to match package.json */
    "version": "string",

    /** array of program parameters, see param config */
    "params": [],

    /** array of program options, see option config */
    "options": [],

    /** array of program commands */
    "commands": []
}
```

### Command Configuration

```javascript
{
    /** name of the command */
    "name": "string"

    /** name of the class method mapped with the command */
    "method": "string"

    /** help text for the command */
    "help": "string",

    /** array of command parameters, see param config */
    "params": [],

    /** array of command options, see option config */
    "options": [],
}
```

### Param Configuration

```javascript
{    
    /** name of the parameter */
    /** required field */
    "name": "string",

    /** help text for the parameter */
    "help": "string",

    /** name of the property for code reference */
    /** not: changing this field when parameter is already 
        auto-generated from method signature will throw a 
        configuration error */ 
    "propName": "string",
    
    /** specifies whether parameter accepts a single (default) 
        value or a list of values e.g. arg1 arg2 arg3 ...*/
    "type": "single | list",

    /** if set to true, make sure value is supplied for the 
        parameter */
    "required": true|false, 

    /** string array specifies list of accepted values for the 
        parameter, throws error different value is supplied. 
        To prevent error default value must be provided to 
        the "value" field */
    "acceptOnly": ["string"],
 
    /** default value, must be one of accepted values */
    "value": "string"
}
```

### Option Configuration

```javascript
{    
    /** name of the option */
    /** required field */
    "name": "string",
 
    /** help text for the option */
    "help": "string",
    
    /** name of the property for code reference */
    "propName": "string",
    
    /** string array specifying other possible names for the 
        option, can contain single characters or words */
    "aliases": [ "string" ]

    /** string array specifies list of accepted values for the 
        option, same as parameters */
    "acceptOnly": ["string"],
 
    /** default value, must be one of accepted values */
    "value": "string"
}
```

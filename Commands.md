# Making Commands
 Making commands for this bot isn't the simplest thing, but also isn't super complex once you know the steps.

## Quick Overview
1. Copy the template file and modify it as necessary for the command's type.
2. Add relevant code to the command's call method.
3. Set up the configuration for the command.
4. Add a manual page for the command.

## Using a Template File
 The first step of making a command is to copy the template file for the type of command you are making. Template files are in their relevant directory and start with `t_` to indicate that they are templates.

### cmds/t_cmd.js
 This file is the template for the `BaseCmd` type, but can work for most commands with slight modification. There are two cases regarding command types that will change what the constructor must do.
1. The command will inherit from `BaseCmd`.
	* The first argument of the constructor of this command must be expanded to the arguments of the super constructor. The template implements this, but it's worth noting.
2. The command will inherit from a different type which overloads the `BaseCmd`'s constructor properly. See more about command types [here](Command_Types).
	* Depending on the type of command, the constructor may not need to be overloaded. If this is the case, just remove the constructor line from the template. If not, modify it however in order to fit the needs of the command type.

 Make sure to rename the command class from `TemplateCmd` to whatever it will be and then add the code for the command in place of the comment indicating where to put it.

## Configuring a Command
 Before the bot will load a command and make it available for use, the command must be configure in `config/cmds.json`. The bot reads this file and loads the commands as told. Each command is represented in this configuration file as an object describing how to load it.

### Configuration Fields
 The object representing the command in `config/cmds.json` should have the following fields, or any others it needs:
| Property | Description |
| -------- | ----------- |
| file     | (String) The JavaScript file which defines and exports the command class. |
| orig     | (String) The original alias to use for this command. This is what will be what the `args[0]` will evaluate to when the command is called. Make it somewhat descriptive while still being short. |
| aliases  | (Object) An object where keys are aliases and values are their substitutions. Substitutions are subject to further parsing - the parser starts from scratch after substituting its value, but will not de-alias further to prevent recursion. |
| ctorArgs | (Array\|\*) An array of the arguments passed to the constructor after the base arguments array. If this isn't an instance of Array, the bot will use a switch statement to find what value matches, and use that code to construct the command. If the case isn't met, it will throw an error and refuse to run. |
| manpage  | (String) **Optional**: Specifies where in the man/ folder to find the manual page of the command. If not specified and the command class properly inherits from `BaseCmd`, `<orig>.txt` under the man/ folder will be used instead. *Note that this behavior is defined in the `BaseCmd` constructor.* |

## Adding a Manual Page
 Every command should come with a manual page, even if it's a simple command. A manual page in it's simplest form is a plain text file in the man/ folder. It's good practice, in dogerish's opinion, to make manual pages modular, meaning they use curly-brace substitution and other neat features. To get started, simply copy the template manual (`t_man.txt`) and build off of that. See more info on manual pages [here](Manual_Pages).

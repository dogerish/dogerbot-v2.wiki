Manual pages are plain text files that are processed each time the `man` command is used. They have special syntax which goes on top of Discord's markdown syntax.

# Syntax and Parser Rules
* The parser works one line at a time.
* Blank lines are ignored.
* Lines starting with a `#` define the start of a new field
	* If the next 5 characters of the line match a keyword, the rest of the line will be substituted and used for special things. Keywords and what they affect:
		* TITLE: the embed title
		* DESCR: the embed description AND the output of `--whatis`
		* COLOR: the embed color, converted to number with `Number()`.
	* Otherwise, the rest of the line (everything after the `#`) will be substituted and used as the field's name.
* If the first character of the line is a tab, all tabs in the line will be replaced with `|--> ` since Discord embeds don't support tabs or repeated white space characters.
* If this line doesn't define a new field, the contents will be substituted and added to the current field, if one exists. Line breaks are preserved.
* Content from a `{` to the corresponding `}` or the end of the line (no escaping, only layering/depth) is passed to `eval()`.
	* Errors: if there is an error in the code, it will be logged to `stderr` and instead of replacing it with the value of the code, it's replaced with `<INTERNAL ERROR>`.
	* Scope
		* Each line is its own function call, but the variable `tmp` is preserved throughout lines.
		* Useful variables in scope:
			* File scope:
				* `utils`: The imported utilities.
				* `cfg`: The imported configuration.
			* Function (per line) scope:
				* `msg`: (Discord.Message) The message that requested this manual.
				* `cmdname`: (String) The name of the command whose manual was requested.
				* `cmd`: (BaseCmd) The command instance of the command whose manual was requested.
			* `tmp`: (\*) Undefined by default, optionally use for storing data between lines.
	* Replacement: the code between matching curly braces will be replaced with the value of it executed. For example, `3 {(3 === 4) ? "is" : "isn't"} equal to 4` would become `3 isn't equal to 4`.

# Good Practice and Notation
All manual pages should contain:
* A title, typically the name of the command
* A description, showing the usage in one line.
* If the command takes options, a field about options, stating options and what they do.
* If the command takes arguments, a field about arguments, stating what they are and what they do.
* An overview field that gives a somewhat detailed description of what the command does.
* A field about notes or remarks if there are any specific things to note about the command.
* A field for examples, giving examples and describing what they do.
* A field about errors, if this command gives any cryptic errors that need explaining.
* A field about permissions, if this command depends on them.
* Any other fields needed to fully document the command.

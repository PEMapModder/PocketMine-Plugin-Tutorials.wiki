# Initialization of the Core Code
Finally we have arrived at the station of PHP!

I might not be going to explain the code line by line. You can test or read official PHP documentation if you want to understand.

The keyboard keys in this tutorial is about Windows.

In this example, we assume the plugin main class was set to `your\name\space\Main`.

First, the main class file of each plugin starts like this:

```php
<?php

namespace your\namspace;

use pocketmine\plugin\PluginBase;

class Main extends PluginBase{
}
```

Note: if you see the gray words in the code boxes, they are called _comments_. Comments can be added in code by:
* writing `//` or `#` at the middle or beginning of a line, and then the comment after the symbol. You can set the whole line into comment or "uncomment" the line (this is a common way to make a line of code not be run while reserving it in the file) by using Ctrl+Q in NotePad++ or Ctrl+/ in PHPStorm.
* putting the comment between `/*` and `*/`.

## Simple way to register commands
Remember our `plugin.yml` file? Well, registering commands is usually done there because it is the simplest.
I assume that if you are reading this wiki, you must know how to run a command and what it is.

To make the concept more clear, I will define the elements of a plugin command:
* Name of the command
* Description of the command
* Usage message of the command
* Permission of the command (permission things will be explained later, but this is about who can use the command)
* Code to run when the command is sent
* Aliases which when used are equal to using the command itself
* The plugin that owns the command (whereby the command should be disabled when the plugin is disabled)

So, similar to the plugin description, a command and its properties are registered similarly.

Now, for an example.

We have commands `/burn` and `/gift`. Look at the following and see if you understand the commands:
```yaml
commands:
  burn:
	description: Burn a player
	usage: /burn <player> [seconds = 30]
	aliases: [fire, smite]
  gift:
	description: Give 64 diamonds to a player
	aliases: [diamond, diamonds]
```

This outline clearly explains the functions and properties of the commands. In fact, this outline is the description you need to put in `plugin.yml`.

Now, to execute the commands.

The function to run the command is at the main class. First you have to define a function called onCommand.

```php
# ...
class Main extends PluginBase{
	public function onCommand(CommandSender $sender, Command $command, $label, array $args){
	}
}
```

`CommandSender` and `Command` are called "class type hints". Since they are classes, you must do the `use` by adding this to the beginning, around the `use` of PluginBase:

```php
# ...
use pocketmine\command\Command;
use pocketmine\command\CommandSender;
```

Where can you find these paths, though? We find it by searching the PocketMine source code. There is a file called Command.php, and it is located at `src/pocketmine/command/Command.php`. This is the same principle as how you created the file. Do the same for CommandSender. As for `array`, it is a natural data type in PHP. Therefore, we do not need to `use` it.

Now, we _really_ come to the actual running code.

First, inside the curly spaces (after the onCommand() declaration above), add a line.

```php
		$commandName = $command->getName();
```

Each line in PHP that does something is called a _statement_. There are multiple types of statements, including _assignments_, _variable setter_, _function calling_. There are other types, but these three are the most important ones. All statements end with the symbol `;` (semicolon). If you forget it, the code will crash.

This line _sets_ a variable called `$commandName`. Variables should be named with the same convention as that of class names, but with lower case in the first alphabet. Also, it must start with `$`. A variable is something that stores a _value_. The value can be anything including nothing. (This is no joke. You will understand the difference later.) When you _set_ a variable, you have to put **one** equal sign `=` at the middle, the variable name at the left and the _value_ at the right.

The _value_ can be many things. Examples:
* Other variables
* A [literal](Syntax%20stubs#literals) or a constant
* Result from an [operator expression](Syntax%20stubs#Operators)
* Result of a function (explained later on this page).

The value of a variable can be resolved by directly putting the variable name into the code.

Now, about `$command->getName()`.

In PHP, there is only one variable that is defined by default and you cannot assign another value to it. It is `$this`. `$this`, as its name tells, is yourself. In PHP, it means _this class_. Then how did `$command` come about?

`$command`, if you search carefully, is defined at the function declaration (`Command $command`). You can in fact change $command to anything, as long as it does not have the same name as another variable. These variables defined at the function declaration are called _parameters_. A parameter (a.k.a. argument) is defined by the code that calls your function. In this case, these parameters are defined at the PocketMine API, which you do not need to look at (because I already looked at it for you and it is not necessary for you to look at that; just read this). The PocketMine API passes four variables of command sender, command, command label and arguments (command arguments, which the command sender inputed) into your function. The PHP engine would remember the sequence of the four variables. So if you, instead of `$sender, $command` you write `$command, $sender`, the command sender value will be stored into $command and the command value will be stored into $sender. Since we are coding not playing hide-and-seek, do **not** try to trick others by putting strange variable names, because you **will surely** be the first one tricked.

As I had said, `$command` is an object (instance) of `Command`. Therefore, open Command.php and view the functions inside by searching `public function `. The name of a command can be obtained by the getName() function, so we will use `$command->getName()`.

###### To save space, I will put the explanation at the comments inside the code. **Please remember that you do NOT need to copy the comments too**.

Commands
===

## The simplest way to register a command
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

This outline clearly explains the functions and properties of the commands. In fact, this outline is the description you need to put in `plugin.yml`. So our `plugin.yml` becomes:

Now, to execute the commands. Go back to our PHP file (the main class). Look at the file again. We have:

```php
<?php

namespace your\name\space;

use pocketmine\plugin\PluginBase;

class Main extends PluginBase{
}
```

Notice the curly braces (`{}`)? Always remember, in PHP code, curly braces are used to contain something. And this time, it is used to contain our command function. First, you should have a function called `onCommand()`, like this:

```php
<?php

namespace your\name\space;

use pocketmine\plugin\PluginBase;

class Main extends PluginBase{
	public function onCommand(){
	}
}
```

This is the basic structure of a function. What is a function?

A function is like a batch file or a command block in Minecraft. It contains a group of executive code (or like running commands when a command block is triggered), which means these code would actually _do something_. By calling a function, it is like you click a button. The things that are contained in the function (like the commands in the command block) will be run.

However, in order to know what commands is executed and what arguments (like the `<seconds>` in commands) the player sent, and who sent it, etc., we have to accept parameters in the function. What are parameters?

**Assume** we have a function called `heal()`. You have to tell the function how many hearts you want to heal the player, right? So, you would add a number, like `2`, to `heal(2)`, to symbolize that you want to heal two half-hearts, for example. There doesn't exist such function, though.

In `onCommand()`, we must accept four parameters. They are, respesctively:
* the sender of the command
* the command sent (the first word of the command without the `/` slash)
* the label of the command (you won't use this, so just put the parameter here and ignore it)
* the arguments of the command call (the words starting from the first word of the command)

So, we will change the function into this:

```php
<?php

namespace your\name\space;

use pocketmine\plugin\PluginBase;

class Main extends PluginBase{
	public function onCommand($sender, $command, $label, $args){ // $args is for short for arguments.
	}
}
```

You can change the names of the parameters (`$sender`, `$command`, `$label`, `$args`) into anything. However, you **MUST** remember that:
* The names must start with a dollar sign `$`
* The name must not be `$this`
* The names must follow the same naming rules of a class (only contain A-Z, a-z, 0-9 and `_`, but start with A-Z or a-z), and you are advised to use the same convention as naming a class except you start with lowercase. Examples:
  * my first parameter: `$myFirstParameter`
  * parameter number 0: `$parameterNumber0`
* Changing the order of the parameters (e.g. change to `$cmd, $sender, $args, $label`) changes the values of the parameters. PHP doesn't know what you want. And then, the value originally for `$sender` would go to `$cmd`, and the value originally for `$cmd` goes to `$sender`, vice versa for `$args` and `$label`.

Due to some limitations in PHP, you must specify that the first parameter is a `pocketmine\command\CommandSender`, the second is a `pocketmine\command\Command`, and the fourth is an `array`. I will explain what these mean later. Anyway, you have to specify these:

```
	public function onCommand(\pocketmine\command\CommandSender $sender, \pocketmine\command\Command $command, $label, array $args){
	}
```

It sounds annoying, right? You don't want to write the full path of the type names of the arguments every time. For class names (`\pocketmine\command\CommandSender` and `\pocketmine\command\Command`), you can write `CommandSender` and `Command` directly. However, you have to tell the parser of your code (the part of PHP that parses your code when it is loaded) that these words refer to the full path names. Therefore, at the beginning, similar to `PluginBase`, write the `use` lines and change the shortened words below:

```php
<?php
namespace your\name\space;

use pocketmine\command\Command;
use pocketmine\command\CommandSender;
use pocektmine\plugin\PluginBase;

class Main extends PluginBase{
	public function onCommand(CommandSender $sender, Command $cmd, $label, array $args){
	}
}
```

We have finally gone through the structure of the function. Now, we are writing the code to be run.

First, we have to learn how to write a PHP line.

A line of PHP code is not necessarily in an independent line, although a readable code should be like that. (Don't try to hide your code by deleting all line separators. You have to let yourself read first. When you get advanced, you always have to play with several files and each with hundreds of lines. Don't trust your memory. You simply waste your time by doing that. Moreover, others can just edit their downloaded file and read easily after a few minutes work) It **always** ends with a semicolon (`;`), even if it is the last line. We call a line of executive code a _statement_.

There are several types of statements. They are, basically:
* Variable assignments
* Function calls
* Syntax statements

### Variable assignments
A variable is a place that you store a value. A value can be a string (a.k.a. `text`), a number, an array, an object, and many more types. But in conclusion, it is something that saves a value, and you can get the value by mentioning the variable name. A variable name has exactly the same rules as that of a function parameter. In fact, a parameter is a kind of variable.

The basic type of variable assignment is `<variable name> = <value>`, where `<variable name>` should be replaced by the variable name, and `<value>` is an expression of the value you want to store. As for how to express a value, it will be explained below. Example: `$var0 = 0;`.

### Function calls
There are many functions in PHP. You can find them all at [the official PHP website](http://php.net), but there are too many that I am not going to explain them one by one. In general, you run these functions by typing `functionName($parameter0, $parameter1, ...)`. (And of course don't put the ... there)

PocketMine API functions, however, should not be called in this way. They are member functions of classes, just like `onCommand()` in the `Main` class. First, you have to get an instance of that class. For example, if you want to send chat to a player, you have to get the instance of that player first. If you want to get it with a name, you can get it using the `getPlayer()` function in the Server class, but you need to get the instance of the server first. You can get the instance of the server using `$this->getServer()`, but all these are too complicated at the moment. We will look at them later. Anyway, memer functions of classes can be called using `<value>-><function name>(<parameters>)`. We will have many examples of this later.
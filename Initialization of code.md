# Initialization of the Core Code
Finally we have arrived at the station of PHP!

I might not be going to explain the code line by line. You can test or read official PHP documentation if you want to understand.

The keyboard keys in this tutorial is about Windows.

In this example, we assume the plugin main class was set to `your\namespace\Main`.

First, the main class file of each plugin starts like this:

```php
<?php

namespace your\namespace;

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
...
class Main extends PluginBase{
    public function onCommand(CommandSender $sender, 
}
```

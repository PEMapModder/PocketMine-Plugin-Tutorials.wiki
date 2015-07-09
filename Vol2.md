Volume 2
===

Introduction
===
Before we go on, I would like to ask a question. 

> What can a plugin do? What is it for?

This is a tricky question. Everyone knows that plugins add things to PocketMine, but few can classify their main uses. Plugins can basically do anything, but three main components are _commands_, _event handling_ and _scheduled tasks_. We are going to discuss about them one by one in this volume.

Registering commands
===
We are going to register a command called `/greet`.

It is very easy to register a command. You don't even need to write PHP code. Remember our old `plugin.yml`? Time to open it again. The last time we saved it, it should be like this:

```yaml
name: MyPlugin
version: 1.0.0
author: YourName
api: 1.12.0
main: yourname\myplugin\MyPlugin
```

The next part is going to be about commands, so add a new line `commands:`

```yaml
name: MyPlugin
version: 1.0.0
author: YourName
api: 1.12.0
main: yourname\myplugin\MyPlugin
commands:
```

To add a command, write down its name `greet`, description (as shown in /help) `Send back a message` and usage message `/greet<usage here>`:

```yaml
name: MyPlugin
version: 1.0.0
author: YourName
api: 1.12.0
main: yourname\myplugin\MyPlugin
commands:
  greet:
    description: Send back a message
    usage: /greet <usage here>
```

It is pretty straightforward. You would understand what this thing means even if I didn't teach you. 

You can add multiple commands:

```yaml
name: MyPlugin
version: 1.0.0
author: YourName
api: 1.12.0
main: yourname\myplugin\MyPlugin
commands:
  greet:
    description: Send back a message
    usage: /greet <usage here>
  another-command:
    description: This is another command
    usage: /another-command <argument> <another argument>
```

Hmm, typing /greet every time seems to be too troublesome. What about adding aliases? In this way, typing /hey or /hi would be converted into /greet automatically.

```yaml
name: MyPlugin
version: 1.0.0
author: YourName
api: 1.12.0
main: yourname\myplugin\MyPlugin
commands:
  hi:
    description: Send back a message
    usage: /greet <usage here>
    aliases: [hey, hi]
  another-command:
    description: This is another command
    usage: /another-command <argument> <another argument>
```

Note that it must be called `aliases` not `alias`. Use a pair of square braces (`[]`) to contain the aliases, and separate the aliases by commas (`,`).

> Note: commands must not contain colons (`:`) or spaces. This is because colons are used to specify the owner of a command (you don't need to care about this as it rarely happens), and spaces are used to separate the command name and the arguments behind it.

Anyway, we have registered the command, but we haven't yet added the function to handle the command. Now, we are heading  to our first PHP function. We are going to write _real_ code, where we are seeing infinite possibilities.

Handling commands
===
We handle commands in a `function` in your main class called `onCommand`.

Before doing anything else, again, look at this code and copy it into your main class's _class body_, i.e. between the `class ... PluginBase{` line and the `}` line.

```php
  public function onCommand(CommandSender $sender, Command $command, $label, array $args){
    $commandName = $command->getName();
    if($commandName === "greet"){
      $sender->sendMessage("Hi!");
      return true;
    }
  }
```

Also, in the `use` statements at the beginning, `use` the following classes:

```php
use pocketmine\command\Command;
use pocketmine\command\ComamndSender;
```

Don't read below yet. Read the code above. How much do you understand?

Now let's see if you are correct.

## Functions
Functions originate from mathematics. A common notation for a mathematical function is `f(x)`. For example, `f(x) = 3x + 2`, which means that writing `f(x)` is equivalent to writing `3x + 2`, and writing `f(12)` is equivalent to `3 * 12 + 2`, which is `38`.

In PHP, we write `f(x) = 3x + 2` like this:

```php
function f($x){
  return 3 * $x + 2;
}
```

* On the first line, `function` means you are _defining a function_.
* The next word, `f`, is the _function name_.
* The things inside the parentheses `()` are known as _parameters_ or _arguments_. `$x` is an example of a _parameter_. All parameters must start with `$`, followed by a _parameter name_. The rules for a parameter name is same as that of a class name (`A-Z` `a-z` `0-9` `_`), except that the convention for variables is to start with a lowercase word (like `thisIsName` instead of `ThisIsName`). `$x` represents the value passed in. For example, if someone uses `f(12)`, `$x` will represent the `12`.
* The content between the `{` and the `}` is called the _function body_. When someone uses the function, the code inside the _function body_ is run.

In this function, the _function body_ is `return 3 * $x + 2;`. `return` means that the expression between `return ` and `;` will be set as the function's _result_, a.k.a. _function return value_ in PHP. In this case, the function's return value is `3 * $x + 2`. If `$x` represents `12`, the function's return value will become `3 * 12 + 2`, and hence the return value is 38.

The `return` line is known as the _return statement_. As you can guess, there are other types of _statements_ apart from a _return statement_.

Actually, a function body can contain a theoretically infinite number of statements. Each statement is _delimited_ (i.e. marked as ended) by a semicolon `;`.

> unfinished page

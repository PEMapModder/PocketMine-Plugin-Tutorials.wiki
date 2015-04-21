Starting your plugin project
===
# First of all
It is a curious fact that my school subjects' first chapters are always "What is geography", "Introducing biology", "Definition of economics", blah blah blah, as if we don't know what we are studying, and I always fall asleep on those lessons. However, I believe that some readers of this tutorial only know that plugins are to add functions to a PocketMine server and nothing else. Therefore, it seems that there is the need to explain what a plugin is.

In simple words, a plugin is a file of compiled PHP code. We will talk about how to create a testable plugin later, but first of all, a plugin contains the following:
* plugin description in a file called plugin.yml
* core code in PHP language that is run by the server

A plugin basically includes these features:
* Do something when a player runs a command using `/command arguments`
* Do something when an event occurs. An event means something happens or someone does something, such as a player moves, the server stops, a player quits the game, etc.
* Do something for a scheduled interval of time.

# Preparing your working environment
Now we have finished the appetizers (sorry if it is the opposite function :P) we should start preparing our plugin.

First, all code need to be tested in case of any careless mistakes. To test it, you must get a PocketMine-MP server running on your device. If you don't know how to do that, learn it yourself because it is pretty basic. (don't be discouraged if you don't) In order to make the tutorial simple, I assume that your PocketMine-MP is installed at a folder called /PocketMine/

Now, the next thing you need is a way to run your plugin. I advise you to use DevTools, an official plugin by the PocketMine team, since it is the most convenient. If you don't know how to install it, read it on the internet.

The next step is to create your plugin. Just like how you installed a plugin, you need to create an empty folder at /PocketMine/plugins/ with any names you like. This name really doesn't affect the plugin at all. For example in this plugin, our folder is /PocketMine/plugins/MyEgPlugin. For the sake of simplicity, we will call it `plugin/` like `plugin/plugin.yml for example.

The next thing we have to do is to write the code for the plugin. But before that happens, you have to write a computer-readable description about the plugin first so that the server knows what your plugin is, what it needs, when should it be loaded, who wrote it, etc. We do this at a file called `plugin/plugin.yml`.

The file plugin.yml is in the form of YAML. If you own a server, you should know how to edit YAML files from other plugins. However, different from that, you don't need to put the `---` at the beginning.

Anyway, a YAML file is like a list. Each line contains the name and value of one description item. For plugin.yml, it must contain the following (the word in the first `code box` in a line is the name of the item):
* `name` of the plugin. A good name always contains only A-Z, a-z, 0-9, hyphen `-` and underscore `_`.
* `version` of the plugin. It is common to name versions via numbers with dots, the first number standing for the major version, the second one for the minor version. We can look at this later.
* supported `api` version of the plugin. The latest version is `1.1.0`, but you should write the minimum API level you need here, so put `[1.0.0]`.
* `load` order of the plugin. It can be either `POSTWORLD` or `STARTUP`. Unless necessary, my advice is to use `POSTWORLD`, which is executed later. If you omit this line, it will become the default (`POSTWORLD`).
* `main` class of the plugin. What is a class? I'll answer that later. Leave this alone first.
* There are some other optional, but not necessary items, including:
 * `prefix`: By default messages to console are prefixed by your plugin name. This field can be used to set an independent prefix.
 * `author` or `authors`: Your name or your names. If there are multiple authors, use the array form (`[]`)
 
And so this is our example plugin's `plugin.yml`:

```php
name: ExamplePlugin
version: 1.0.0
api: [1.0.0]
main: your\name\space\MainClass
author: PEMapModder
```

The `main` line will be explained below.

## Real code now
Now finally we arrive at the core PHP code. First you need to think of your plugin's _namespace_.

A namespace (plus your class names) is the unique identifier of your code. Usually, a namespace is your name plus your plugin name. Namespaces are like a file system. Different parts of it are separated by a backslash. For example, my name is PEMapModder and I'm making a plugin called ExamplePlugin. Then the namespace will be pemapmodder\exampleplugin.

Note that namespaces are case-insensitive. For example, pemapmodder and PEMapModder are the same. Also, namespaces starting with mojang, minecraft or pocketmine (case-insensitive) are not allowed. They'll not be loaded.

Now, create folder `/src/`. Then create folders according to your namespace. For example, `pemapmodder\exampleplugin` should create folders to `/src/pemapmodder/exampleplugin`.

Now it comes to your main file of code. You should think of your class name of the main class. Since it has a namespace, you don't need to worry about duplications, as long as your namespace is not duplication.

Now we finally come to the real code! But before starting your code, you need a text editor to edit your code. Look [here](IDEs) for good text editors (or IDEs, integrated development environments).

For what code to write inside the main class, read [this](Initialization%20of%20code).

**Note: Classes and namespaces must be named according to the general code naming rule: it must only contain A-Z, a-z and 0-9 as well as underscores. By convention, class names start with upper case with new words started by upper case letters and without underscores, and namespaces are totally lower case without underscores at all. Look at other people's way of naming namespaces and classes for example.**
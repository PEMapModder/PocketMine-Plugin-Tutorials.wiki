Starting your Plugin Project
===
So, after all those numerous data tyupes and syntax rules, we finally can start our project.

A plugin usually contains the following:
* commands
 * do something when a player issues a command
 * make your command visible at `/help` list for players with the permission to
* event listeners
 * e.g. do something when a player joins the game)
* scheduled functions
 * e.g. do something every 10 seconds, or after 120 seconds.
* permissions
 * let other plugins know if the player has that permission or change it

## Creating it on your disk
1. Install PocketMine-MP in your computer.
1. Download [DevTools](http://forums.pocketmine.net/plugins/devtools.515/) and install it in the folder. (In this tutorial, we call the plugins folder `/PocketMine/plugins/`)
1. Create a folder at `/PocketMine/plugins`. (In this tutorial, we call this folder `/PocketMine/plugins/MyPlugin`)
1. Create a new file at `/PocketMine/plugins/MyPlugin/plugin.yml`.
1. Create a folder at `/PocketMine/plugins/MyPlugin/src/`.

Now, at `plugin.yml`, you need to put a YAML for the description of the plugin. Remember the format of YAML? However, you don't need to put `---` here. This is what I am putting here:

```yaml
name: MyPlugin
author: PEMapModder
version: 0.0
api: [1.0.0]
load: POSTWORLD
main: myplugin\MainClass
```

Now let me explain the properties one by one.

* `name` is the name of your plugin. You are advised to put no spaces at the plugin name, as that would trigger a warning when it loads (but it will still load anyway, but well, bad practice).
* `author`, obviously, is your own name. If there are multiple authors, you can replace this line by `authors: [PEMapModder, iJoshuaHD] where the names are separated by commas `, ` in the square brackets.
* `version` is your custom plugin version name. It can be anything, string or number.
* `api` is the API version. The current API version (which this tutorial is up to) is `1.0.0`. The API name(s) must be in an array. If there are mutliple API versions, just put `[1.0.0, 1.0.1]`.
* `load` is the time for the plugin to load. Case-insensitively, you can put `POSTWORLD` or `STARTUP` for that. Unless necessary, my suggestion is `POSTWORLD`.

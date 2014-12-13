Usf ing configs
===
This page is about using config.yml to allow users to configure the plugin. You are not encouraged to save data using methods on this page. Make a separate database/file for saving data instead.

## Initialize the config
First, in your plugin directory, create a folder called `resources` (next to `src`) (if you don't already have it). Then, inside it, create the file `config.yml`.

Then, write the default contents of your config into the file. You may include comments as well by writing them after a `#` in a line. For example:

```yaml
---
# when the player dies...
on-death: kick # you can put "kick" or "ban" here
# what is the kick message/ban reason?
message: death
...
```

Note that the comments will be erased once you save() the config inside the plugin, so only read the config file inside the plugin.

Now, in the `onEnable()` function of your plugin, add these two lines (anywhere inside, but I recommend in the beginning):

```php
$this->saveDefaultConfig();
$this->reloadConfig();
```

These two lines copy your config.yml into your plugin's data folder (in runtime) and read it.

## Reading the config
We're doing a plugin that kicks a player or bans a player in this example. Should we kick or ban? We will let the config file decide.

This is the handler of a PlayerDeathEvent inside the main class:

```php
public function onPlayerDeath(PlayerDeathEvent $ev){
    $player = $ev->getPlayer();
    $action = $this->getConfig()->get("on-death"); # this is the string obtained from the config file
    $message = $this->getConfig()->get("message");
    switch($action){
        case "kick":
            $player->kick($message);
            break;
        case " ban":
            $player->kick("Banned: $message");
            $banList = $this->getServer()->getNameBans(); // this gets the ban list of the server.
            $banList->addBan(strtolower($player->getName()), $message);
            break;
    }
}
```

By `$this->getConfig()->get($key)`, you get the value in config.yml (in the data folder) with the key $key. If that value doesn't exist, you will get `false` instead.

If you want to get the whole file as one array, you can use `$this->getConfig()->getAll();`.

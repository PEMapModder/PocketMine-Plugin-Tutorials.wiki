Initialization of the Core Code
===
Finally we have arrived at the station of PHP!

I might not be going to explain the code line by line. You can test or try to read official PHP documentation if you want to understand.

In this example, we have a plugin called ExamplePlugin and the namespace is `your\name\space`. The main class name can be anything, but in this example, I'll use `Main`. Therefore, the _fully qualified name of the class_ is `your\name\space\Main`, but that isn't important right now, and maybe not important forever. xD

As I said, PHP code is the contents in files of the `.php` extension. You should name your file according to the _fully qualified name of the class_, so in this case, `/src/your/name/space/Main.php`. Create this empty file first.

Now, open the min class file (or the folder you put your project in if you use an IDE that has the button "Create new project").

You may ask, what is a class? At the moment, don't ask. You just need one class right now.

And this is what you put in your main class.

```php
<?php

namespace your\name\space;

use pocketmine\plugin\PluginBase;

class Main extends PluginBase{
}
```

Note: if you see the gray words in the code blocks, they are called _comments_. Comments can be added in code by:
* writing `//` or `#` at the middle or beginning of a line, and then the comment after the symbol. You can set the whole line into comment or "uncomment" the line (this is a common way to make a line of code not be run while reserving it in the file) by using Ctrl+Q in NotePad++ or Ctrl+/ in PHPStorm.
* putting the comment between `/*` and `*/`.

These comments are not loaded in the code. They are generally used to explain the line of code.

###### To save space, I will put the explanation at the comments inside the code. **Please remember that you do NOT need to copy the comments too**.

The code above is basic for every plugin. For any reasons, you should not change it. Now, you have a totally empty plugin. It does nothing, but it works.

Before we continue further into the code, please keep in mind that unless you have line comments (by `//` or `#`), or unless the text is in a string literal (i.e. contained in quotes `"` or `'`), as long as you don't split/combine alphanumeral (A-Z, a-z, 0-9) characters and apart/together, you can add/remove any line separators or spaces in your code. Namespace paths should not be broken down either.

Click [here](Registering%20and%20executing%20commands) to go to the next page for how to add and execute commands.

# PHP Basic Syntax

Basically, a PHP script is a file that begins with `<?php`.

However, that file contains nothing. To make it contain something, you must add something in it.

## Adding a Class
In a PocketMine-MP plugin, you need to define a class in the very first file you create. This is how you create a PHP file with a class:

```php
<?php

class ClassNameHere{
}
```

The class name must be anything here: `A-Z`, `a-z`, `0-9` and `_`. By convention, we connect words in a class name not by underscores (`_`), but using a "Camel" case. For example:

```
hello => Hello
hello world => HelloWorld
hello 123 => Hello123
hello world - hello kitty => HelloWorld_HelloKitty
```

Classes names should never start with numbers or underscores. Keep in mind with this.

## Definition of a Class
First of all, what does the word `class` mean to you? Checking the dictionary, there are multiple definitions. The definition here is `type`.

There are multiple types of data in PHP, including pure numbers i.e. integer (`integer` or `int` in code) and decimal numbers (floating point numbers, `float` or `double`), texts (`string`) (texts of any words and characters, from Japanese characters to French alphabets, from numbers to symbols), booleans (`bool` or `boolean` in code) i.e. `true` and `false`, _resources (ignore this currently), callbacks (ignore this currently), _arrays (`array`) containing multiple items of any data types, null (`null`) that means there is nothing, and finally, objects (`object`).

### Literals
The basic units of data in PHP are null, booleans, numbers and strings. Other data types are just based on them.

You can get a boolean or null by just typing it literally: `true`, `false` and `null`. Uppercase and lowercase of these three don't matter, but the convention is to leave them in lowercase.

For numbers, you also type them literally, for instance, `12345678`, `1.5327`. You can also use `E` or `e` for large numbers, such as `1.03E+3` for 1030 (`1.30 * 10 ^ (+3) = 1030`). If you want to express numbers in hexadecimal radixes, put `0x` in front, like `0xdeadc0de` and `0xFACEB00C` (LOL). For binary numbers, use `0b`, like `0b1010101092939` and `0b01`. However, note that `0x` and `0b` numbers should at least contain 2 digits (`0b01` not `0b1`).

For strings, you can put the text you want to put literally between quotes (`'` or `"`). Usually we use `"`, since it contains more features. (Look at [here](http://php.net/manual/en/language.types.strings.php) for details about the limitations and advantages of `'`, as well as about HereDoc and NowDoc, if it won't stir up your brain into pieces.) We use **escape** sequences to include some speical characters by the escape sign (backslash `\`), including `\$`, `\"`, `\n` and `\r` for new lines (search about CRLF for the difference), `\t` for tabs, `\v` for vertical tabs, and `\\` of course. You can spread string literals multi-line, but this is discouraged as strange things on tabs sometimes occur.

An array is something that contains multiple items of data. These items can be of any data types, including other arrays. Detailed explanation will be given later.

An object is something like an array. There are many types of objects. Every time you declare a `class`, there is a new type of `object`. A new object can be obtained through `new ClassName()`.

## Back to our class...
Back to our class, we need to add functions for it in order for some code to be run.

This is how we declare a function inside a class:

```php
class ClassName{
    public function functionName(){
    }
}
```

As you notice, the function name has the same rules as for class names. However, in convention, we start function names with lowercase instead of uppercase.

When a `new` instance of an `object` is created, we call it the "construction of the object". If there is such function, the `__construct()` method in the class is called. Examples:

```php
class ClassName{
    public function __construct(){
        echo "Hello world! A new object of class ClassName has been constructed!";
    }
}
```

In the example, `echo` is a keyword that prints text on console. However, in PocketMine-MP, you should use a console() function instead. We will talk about that later.

So, if some code types `new ClassName()` or `new ClassName`, the above text ("Hello world ...") will be printed on console.

## Variables
Inside a function, this is where we actually get something to be working.

Basically, if we don't have the ability to store data, a program is mostly useless. (not absolutely, but mostly) So how do we store our data in a PHP script?

As you see from the title, we store them in a variable. We are talking about **local variables**, the simplest type of variables, first of all.

Local variables are variables save locally (inside the function only, and the **variable** (not the object or whatever datum) itself destroyed after the function ends. It is really easy to save data into a variable:

```php
$variableName = "variable content";
```

Now, in our function, a variable with `$variableName` contains the value of `"variable content"`. As you notice, variable names have the same rules as for function names, except that a `$` is required at the beginning.

When a object is inside a class, you can call function `myFunction()` of the object class by `$variable->myFunction()`.

However, there are some functions not in classes, including count(), substr(), blah blah. You can find them all at http://php.net/manual/en (so many that I will not explain them one by one.

In normal functions, they have a return value of `null`. However, if you add a line `return $result` ($result can be anything from literals to variables), calling the function is equal to a function.

Example:
```php
$a= new MyClass;
$b = 5;
$c = $a->myFunction();
```

You can also pass **parameters** in functions. In `function myFunction($param0, $param1)`, you must call this function with `myFunction($a, $b)`. You can also call them with `myFunction(5, 3)`, where the two parameters must be in the brackets `()` (parentheses) in correct order, separated by commas (`,`). Anything with a value can be put as a parameter, including a variable, a literal and a function call.

Example: (the `.` in the last line in the function is an **operator** that links to string literals together, which can be used like a function call result)

```php
class MyClass{
  public function __construct($param){
    var_dump($param);
  }
  public function myFunction($abc, $def){
    echo $abc;
    echo "\n";
    echo $def;
    echo "\n";
    return $abc.$def;
  }
}
// hello this line is a comment line
# this is also a comment line
# anything after // or # in a line, if these symbols are not in string literals, will be ignored by the PHP engine
// any code between /* and */ that are not in string literals will have the same (useless) effect as after //, except it can be spread multi line
$mc = new MyClass(1);
echo "Constructed a new instance of MyClass\n";
var_dump($mc->myFunction("ABC", "def"));
```

The function `var_dump($var)` dumps (prints) a variable's type, content and alike information onto console.

The above code will output this:
```
int(1)
Constructed a new instance of MyClass
ABC
def
string(ABCdef)
```

Note that, although discouraged to do so, you can put code outside the class as in the above example, which will be run when the file is first loaded.

**Real-life examples!**

Now, we have the materials to make a rice cooker. What happens when we make a rice cooker? Answer: Our table get more heavy.

So we have a class called RiceCooker. Now somebody creates a `new RiceCooker`. Then we put some rice in it and tell it to cook. What will we get from the function `cook($inputRice)`? Answer: We get cooked rice.

```php
class RiceCooker{
    public function __construct(){
        echo "Our table gets more heavy.";
    }
    public function cook($rice){
        $rice = processA($rice);
        $rice = processB($rice);
        return $rice;
    }
}
```

In fact, the principle of classes is like this.

## Operators
Operators are like functions. You have already seen an example of operator: `.` (string joiner)

Below is a table of operators.

| Operator | Name | Description | Example |
| :---: | :---: | :----: | :----: |
| `+` | addition | adds the numbers (or any values [casted](http://php.net/manual/en/language.type.type-juggling.php) to numbers) before and after | `1 + 3`, `3 + 4 + 5` |
| `-` | subtraction | subtracts the number before with the number after | `$a - $b`, `3 - 3` |
| `*` | multiplication | multiplts numbers before and after | similar to above |
| `/` | division | divides the number before with the number after, where a warning is triggered if  divide by 0 | similar to above |
| `%` | remainder | the remainder of the number before divided by the number after | `5 % 3` |
| (cannot be shown here, will be shown below) | bitwise OR | the result if the numbers before and after are changed into binary, and at the same digit if either number is 1 the result has that digit as 1, otherwise 0 | `0b0101 (operator) 0b1001` result is `0b1101` |
| `&` | bitwise AND | the result if the numbers before and after are changed into binary, if at the same digit both numbers has 1 the result has that digit as 1, otherwise 0 | `0b0101 & 0b1101` results in 0b0010 |
| `~` | bitwise NOT | changes all digits of `1` in the binary form of the number after into `0`, and `0` into `1` | `~0b10011` results in 0b01100 |
| `!` | boolean NOT | changes true to false, or the opposite | `!true` results in false |
| `==` and `!=`; `===` and `!==` | equal and not equal; identical and not identical | see http://php.net for difference | `false == 0` is true, `false === 0` is false |
| `or` and `and` | boolean OR and boolean AND | whether the values before and after, when casted to 

The bitwise OR operator is `|`.
To be continued...
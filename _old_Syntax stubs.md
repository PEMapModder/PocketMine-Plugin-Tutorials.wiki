PHP Syntax stubs
===
# Literals
There are several types of literals. Literals are like constants. You can put them directly into code as a value.

## String literals
String literals are strings (texts) that are written _literally_ into the code. The simplest form of a string literal is `"hello world"`. You can also include variables in string literals, such as `"hello world I am $name!"`. If you want to reserve `$` as the character itself, you must put a backslash `\` in front of it. If you want to put the backslash there itself, you must use `\\`. If you want to add a tab, use `\t`. If you want to put a new line (which is the line separator for MCPE chat), use `\n`. If you want to include `"` in the string literal, use `\"` at the place you want to. Most editors can show you the difference.

## Boolean literals and NULL
Booleans (true or false) and `null` can be resolved directly by putting `true`, `false` or `null` at the place of the value. Null means nothing, but we usually don't use it.

## Number literals
Numbers can be used directly, such as `1234`, `1337`, etc. You can also use EXP when the number gets too large, e.g. `1e+10`, `3e+5`, etc. Decimal values are also accepted, such as `3.14` and `0.97`. If you want to express the numbers in hexadecimal form or binary form, prefix the number with `0x` or `0b` respectively. Make sure you don't start integers with `0`, or they will become octal numbers, which is rarely used.

# Operators
From the language syntax perspective, there are three types of operators. All operators have a result that can be used as a value. To make it safe, enclose the operator expression with _parentheses_, e.g. `(1 + 1) * 3`.

## Expression operators
Expression operators are used by putting a value in front of it and another behind it. The following table lists some commonly-used operators.

| Type | Operator | Explanation | Example |
| :--: | :------: | :---------: | :------ |
| Arithmetic | `+` | Add the numbers before and after. If they are not number, it will auto _cast_ them to number | `$number + 1`, `$number0 + $number1`, `1 + 3` |
| Arithmetic | `-` | The value of the number before minus the number after | `3 - 1`, `$number0 - $number1` |
| Arithmetic | `*` | Multiplies the numbers before and after | `3 * 1`, $number0 * $number1` |
| Arithmetic | `/` | Divides the number before by the number after. The result can be a float (with decimal place). Generate an [`E_NOTICE` error](#Errors) if the value after is zero | `3 / 2`, `$distance / $time` |
| Arithmetic | `%` | The remainder of the number before divided by the number after | `60 % 13` |
| String | `.` | Connects the string before and after. If they are not string, it will auto _cast_ them to string | `"Hello "."world"`, `"We have ".($number + 1)." players on this server" |
| Logic | `and` and `&&` | If the front and behind are both true, result true, otherwise false | `$serverStarted and $serverRunning` |
| Logic | `or` and `||` | If the front and behind are both false, result false, otherwise true | `$isAlly or $isTruce` |
| Logic | `===` | Identically equal | `1 === 1`, `$target === $source` |
| Logic | `!==` | Not identically equal | `1 !== 2`, `$input !== $password` |

Note: there is also `==` and `!=`, but don't use them unless you know what the difference is.

## Prefix operators
A prefix operator, if placed before a value, will give a result of a modification of the given value. For example, if `$true` is equal to true, `!$true` will give a result identical to `false`. There is only one commonly used prefix operator, called `!`, which inverses the boolean you pass in.

## Assignment operators
This kind of operators changes the value of the variables passed in without setting the variable again.

Instead of:

```php
$a = $a + $b;
$e = $e * $f;
$i = $i % $j;
$c = $c . $d;
$k = $k << $l;
$m = $m | $n;
# blah blah blah
```

You can instead use:

```php
$a += $b;
$e *= $f;
$i %= $j;
$c .= $d;
$k <<= $l;
$m |= $n;
```

Basically most operators except logical operators can be used with assignments like this. If you are not sure, test them out with an IDE like PHPStorm that tells you when a sytnax error is detected (misusing operators = syntax error). If you don't have one, test them out directly by running the code.

There are also two other assignment operators, called increment and dre

More information can be found at http://php.net/language.operators.php

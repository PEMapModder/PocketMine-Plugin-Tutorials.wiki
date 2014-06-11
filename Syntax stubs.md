PHP Syntax stubs
===
# Literals
There are several types of literals.

## String literals

## 

# Operators
From the language syntax perspective, there are three types of operators.

## Expression operators
Expression operators combines

## Prefix operators

## Assignment operators
This kind of operators changes the value of the variables passed in without setting the variable again.

Instead of:

```php
$a = $a + $b;
$e = $e * $f;
$i = $i % $j;
$k = $k << $l;
$m = $m | $n;
# blah blah blah
```

You can instead use:

```php
$a += $b;
$e *= $f;
$i %= $j;
$k <<= $l;
$m |= $n;
```

Basically most operators except logical operators can be used with assignments like this. If you are not sure, test them out with an IDE like PHPStorm that tells you when a sytnax error is detected (misusing operators = syntax error). If you don't have one, test them out directly by running the code.

There are also two other assignment operators, called increment and dre

More information can be found at http://php.net/language.operators.php

# 50 Interview Questions:
## Q1: What are the common uses of PHP?
 - You can perform system functions, i.e. create, read, write and update files 
 - You can handle forms and emails etc.
 - Create a CRUD and perform these actions on a database
 - Create, Set, Access cookies and variables
 - Encrypt data and set up access restrictions

## Q2: What is PEAR in PHP?
PEAR is a framework for reusable php components, it provides a command line interface to install packages. 

PEAR stands for **PHP Extension and Application Repository**.

## Q3: What is the difference between static and dynamic websites?
### Static Websites:
Content can't be changed after running a script. The site is predefined.
### Dynamic Websites:
The content of a script can be changed at runtime, It's content is regenerated every time a user revisits the page or when the page is reloaded.

## Q4: How to execute a PHP script from the command line?
You can use the PHP CLI(command line interface) and run the php file in the following way:
```
php script.php
```

## Q5: Is PHP case sensitive?
PHP is **partially** case sensitive, meaning that variable names are case sensitive whereas user defined function names aren't.
```$var``` is not the same as ```$VAR```, **BUT** ```myfunction()``` **IS** the same as ```MYFUNCTION()``` .

## Q6: What is the meaning of ‘escaping to PHP’?
The PHP parsing engine needs a way to differentiate PHP code from other elements in the page. The mechanism for doing so is known as ‘escaping to PHP’. Escaping a string means to reduce ambiguity in quotes used in that string, i.e. ```\"$myVariable\"```. 

What ever is entered between the \" and \" is escaped.

## Q7: What are the characteristics of PHP variables?
 - All variables in PHP are denoted with a leading dollar sign ($).
 - The value of a variable is the value of its most recent assignment.
 - Variables are assigned with the = operator, with the variable on the left-hand side and the expression to be evaluated on the right.
 - Variables can, but do not need, to be declared before assignment.
 - Variables in PHP do not have intrinsic types – a variable does not know in advance whether it will be used to store a number or a string of characters.
 - Variables used before they are assigned have default values.

## Q8: What are the different types of PHP variables?
 - **Integers** − are whole numbers, without a decimal point, like 4195.
 - **Doubles** − are floating-point numbers, like 3.14159 or 49.1.
 - **Booleans** − have only two possible values either true or false.
 - **NULL** − is a special type that only has one value: NULL.
 - **Strings** − are sequences of characters, like ‘PHP supports string operations.’
 - **Arrays** − are named and indexed collections of other values.
 - **Objects** − are instances of programmer-defined classes, which can package up both other kinds of values and functions that are specific to the class.
 - **Resources** − are special variables that hold references to resources external to PHP.

## Q9: What are the rules for naming a PHP variable?
1. Variable names must begin with a letter or an underscore.
2. A variable name can consist of numbers, letter or underscore, but cannot use special characters.

## Q10: What are the rules to determine the “truth” of any value which is not already of the Boolean type?
 - If the value is a number, it is false if exactly equal to zero and true otherwise.
 - If the value is a string, it is false if the string is empty (has zero characters) or is the string “0”, and is true otherwise.
 - Values of type NULL are always false.
 - If the value is an array, it is false if it contains no other values, and it is true otherwise. For an object, containing a value means having a member variable that has been assigned a value.
 - Valid resources are true (although some functions that return resources when they are successful will return FALSE when unsuccessful).
 - Don’t use double as Booleans.

## Q11: What is NULL?
NULL is a special data type which can have only one value. A variable of data type NULL is a variable that has no value assigned to it. It can be assigned as follows:
```php
$var = NULL;
```
The special constant NULL is capitalized by convention but actually it is case insensitive. So you can also write it as:
```php
$var = null;
```
A variable that has been assigned the NULL value, consists of the following properties:
 - It evaluates to FALSE in a Boolean context.
 - It returns FALSE when tested with ```IsSet()``` function.

## Q12: How do you define a constant in PHP?
To define a constant you have to use ```define()``` function and to retrieve the value of a constant, you have to simply specifying its name i.e.
```php
// Define the constant "DB_HOST".
define("DB_HOST","localhost");

//Retrieve the value.
echo DB_HOST;
```

If you have defined a constant, it can never be changed or undefined. There is no need to have a constant with a $. A valid constant name starts with a letter or underscore.

## Q13: What is the purpose of constant() function?
The constant() function will return the value of the constant. This is useful when you want to retrieve value of a constant, but you do not know its name, i.e., it is stored in a variable or returned by a function. For example –
```php
<?php 
  define("MINSIZE", 50); 
  echo MINSIZE; 

  // same thing as the previous line
  echo constant("MINSIZE");
?>
```

## Q14: What are the differences between PHP constants and variables?

| Constants | Variables |
| --- | --- |
| There is no need to write dollar ($) sign before a constant | A variable must be written with the dollar ($) sign |
| Constants can only be defined using the define() function | Variables can be defined by simple assignment |
| Constants may be defined and accessed anywhere without regard to variable scoping rules | In PHP, functions by default can only create and access variables within its own scope |
| Constants cannot  be redefined or undefined | Variables can be redefined for each path individually |
This repo contains some resources to help you prep for a technical interview.
**NB!** This only covers php for now.

## Links:

[Top 50 PHP Interview Questions](https://www.edureka.co/blog/interview-questions/php-interview-questions/)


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
## 📔 ES5
---
## 📘 Developer Responsibility

## What is Php
* PHP is an acronym for "PHP: Hypertext Preprocessor"
* PHP is a widely-used, open source scripting language
* PHP scripts are executed on the server
* PHP is free to download and use 
* PHP is server Side Script language
---
## 📘 Echo And Print
* Echo is faster and accepted Multiple arguments
* Echo return string 
```Php
$var ="Aman";
echo 'Hello $var how are you  <br/>'; //singel quotes does not return value of variable 
// Hello $var how are you
echo "Hello $var how are you <br/>" ; // dubble quotes return variable value 
//  Hello Aman how are you
$result = echo "Hello, World!"; // Error
```
**Print**
* Print return value 1 and it's slower than echo and can't take multiple parameter 
```Php
$result = print "Hello, World!<br/>"; // Valid, $result will be 1 Hello, World!
$result = print "Hello, World!";"aman"; // Hello, World! 
```
---  
## 📘 Constant variable
 * In PHP, constants are like variables, but once they are defined, their values cannot be changed or redefined during the script's execution. Constants are case-sensitive by default, and their names traditionally use uppercase letters.
* It's important to note that constants are accessed without the dollar sign ($) unlike variables. Additionally, constants are global, meaning they can be accessed from any part of the script.
```Php
define("num","My Name is aman Kondal<br/>");
echo num;

define("Variable","My Name is aman Kondal",true);
echo VARIABLE;  
```
---
## 📘 Ternary Operator
*The ternary operator is a shorthand way of writing an if...else statement in PHP. It allows you to write a concise, one-liner conditional expression.
```Php
(condition) ? true_expression : false_expression;
// If the `condition` is true, the expression evaluates to `true_expression`.
// If the `condition` is false, the expression evaluates to `false_expression`.
```
```Php
$age = 25;
// Ternary operator
$message = ($age >= 18) ? "You are an adult." : "You are a minor.";
echo $message; // Output: You are an adult.
```
---
## 📘 While Loop && Do While Loop
**While**
* In PHP, the while loop is used to repeatedly execute a block of code as long as a specified condition is true. The basic syntax of the while loop is as follows:
```Php
$count = 1;

while ($count <= 5) {
    echo $count . " ";
    $count++;
}
```
**Do While**
* In a do...while loop the condition is tested AFTER executing the statements within the loop. This means that the do...while loop will execute its statements at least once, even if the condition is false
```Php
$i = 8;

do {
  echo $i;
  $i++;
} while ($i < 6);
```
----
## 📘 Nested Loop
* In PHP, a nested loop is a loop inside another loop. You can have various combinations of nested loops, such as a for loop inside a while loop or vice versa. Nested loops are useful when you need to perform repetitive tasks within the context of an outer loop.
```Php
for($i=0;$i<10;$i++){
    for($b=0;$b<$i;$b++){
        echo"*";
    }
    echo"<br/>";
}
//Output
// *
// **
// ***
// ****
// *****
// ******
// *******
// ********
// *********
```
---
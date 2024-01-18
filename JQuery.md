## 📔 ES5
---
## 📘 What is Jquery
* jQuery is a fast, small, and feature-rich JavaScript library. It simplifies various tasks, such as HTML document traversal and manipulation, event handling, animation, and AJAX (asynchronous JavaScript and XML) interactions, making it easier to create dynamic and interactive web pages.
```javascript
//Basic Syntax of jquery 
  $(document).ready(function(){
    })
```
```javascript
 <div id="test1">
   <p>Hi I am Aman Kondal from patiala and study in Punjabi university Patiala Last year b.tech in Computer Science</p>
    </div>
    $(document).ready(function(){
       var a= $('#test1').html()
        console.log(a);
    })
//   <p>Hi I am Aman Kondal from patiala and study in Punjabi university Patiala Last year b.tech in Computer Science</p> shw in console
```
---
## 📘 Jquery Selector
* jQuery selectors allow you to select and manipulate HTML element(s).
jQuery selectors are used to "find" (or select) HTML elements based on their name, id, classes, types, attributes, values of attributes and much more. It's based on the existing [CSS Selectors](https://www.w3schools.com/cssref/css_selectors.asp), and in addition, it has some own custom selectors.
```javascript
//Syntax                   Description
$("#myElement")             Selects the element with ID "myElement"
$(".myClass")               Selects all elements with class "myClass"
$(this)                     Selects the current HTML element 
$("p.intro")                Selects all <p> elements with class="intro" 
$("p:first")                Selects the first <p> element 
$("ul li:first")            Selects the first <li> element of the first <ul> 
$("[href]") |               Selects all elements with an href attribute 
$("a[target='_blank']")     Selects all <a> elements with a target attribute value equal to "_blank" 
$("a[target!='_blank']")    Selects all <a> elements with a target attribute value NOT equal to "_blank" 
$(":button")                Selects all <button> elements and <input> elements of type="button" 
$("tr:even")                Selects all even <tr> elements | Try it
$("tr:odd")                 Selects all odd <tr> elements
$("h2 + p")                 Selects all <p> elements that are siblings following an <h2>
$("p").filter(".highlight") Selects all <p> elements with class "highlight"
$("ul > li")                Selects all <li> elements that are direct children of a <ul>
$("[name='username']")      Selects elements with name attribute equal to 'username'

```
---
## 📘 Mouse Events
* All the different visitors' actions that a web page can respond to are called events.
* An event represents the precise moment when something happens.
```javascript
 <h1>Hello jquery Learning Files</h1>
    <div id="test1" style="border:2px solid">
        <p>Hi I am Aman Kondal from patiala and study in Punjabi university Patiala Last year b.tech in Computer Science</p>
    </div>
$(document).ready(function() {
    // Mouse Leave Event
    $('#test1').mouseleave(function() {
        $('#test1').css('background-color', 'green');
        var a = $('#test1').html();
        console.log(a);
    }); //mouseleave changes the background color to green, logs the HTML content to the console, and is triggered when the mouse leaves the element.
    // Click Event
    $('#test1').click(function() {
        $('#test1').css('background-color', 'blue');
    });//click changes the background color to blue and is triggered when the element is clicked.
    // Mouse Enter Event
    $('#test1').mouseenter(function() {
        $('#test1').css('background-color', 'gray');
    });//mouseenter changes the background color to gray and is triggered when the mouse enters the element.
    // Double Click Event
    $('#test1').dblclick(function() {
        $('#test1').css('background-color', 'red');
    });//dblclick changes the background color to red and is triggered when the element is double-clicked.
});
```
---
## 📘 Keyboard Event
* Keyboard events in JavaScript and jQuery allow you to capture and respond to user interactions with the keyboard. 
* The primary keyboard events are
* keydown: Triggered when a key is pressed down.
* keyup: Triggered when a key is released.
* keypress: Triggered when a key is pressed down and produces a character. Note that not all keys produce a character when pressed.
```javascript
 $(document).ready(function() {
        $('body').keypress(function() {
            $(this).css('background-color', 'Green');
        }) //keypress: This event is triggered when a key is pressed down. In your code, it changes the background color to green when a key is pressed down.
        $('body').keyup(function() {
            $(this).css('background-color', 'orange');
        }) //keyup: This event is triggered when a key is released after being pressed. In your code, it changes the background color to orange when a key is released.
        $('body').keydown(function() {
            $(this).css('background-color', 'pink');
        }) //keydown: This event is triggered when a key is pressed down. Similar to keypress, but it doesn't repeat while the key is held down. In your code, it changes the background color to pink when a key is pressed down.
    })
```
--- 
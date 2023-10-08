## 📔 ES5
---
## 📘 Developer Responsibility

Write good code so everyone can read and understand easily
---
## 📘 Javascript
javascript is high-level, object-oriented,Multi-paradigm, Programing-language <br/>
* **High-level**== we don't have to worry about complex stuff like memory management.
* **Object-Oriented**== Based on object for storing most kinds of data.
* **Multi-paradigm**==We can use different styles of programing 
* **Programing-language**==instruct computer to do things
<img width="789" alt="role_of_js" src="https://github.com/amandavid0032/Web-Development/assets/86879390/180c971c-815e-40e9-acd9-7bedc9515c3e">

---
## 📘 Linking Javascript Files
```javascript
<head>
<script>
let js="hello";
if(js === "hello") alert("javascript is Fun!");
  
10+23%2-3 // nothing show anything because we dont give command to print the result
 console.log(10+232*4-3);    
     // console is just an enviroment that bulit to execute a small piece of and show results immediately  so 
    </script>
</head>
<body>
    <h1>Hi This is ls 1 </h1> // this line show when alert function is done
</body>  
</html>
```
---
## 📘 Data type
![Screenshot (201)](https://github.com/amandavid0032/Web-Development/assets/86879390/a7159d63-e2a4-4b3e-bf11-bd965c04b755)
![Screenshot (200)](https://github.com/amandavid0032/Web-Development/assets/86879390/008d5f79-e7aa-4bb2-873b-6eed0d08e2e0)
---
```javascript
    
    let a = 'aman';
    console.log(typeof a); //string
    let b = 123;
    console.log(typeof b); //number
    let c = [1, 2, 3, 4, 5, 6];//In JavaScript, arrays are a special type of object. When you use typeof on an array, 
// it will return "object" because arrays are objects that have additional methods and properties specifically designed for working with ordered 
// collections of data.
    console.log(typeof c);
    let e = true;
    console.log(e) //true
    let f;
    console.log(typeof f); // undefine
    console.log(typeof null);  //object


   let email='amandavid@gmail.com';
   email='aman@mail.com';   // soo let used when we sure the that variable value change in future or anytime;
  
   const dob='2000'; // so const value can't be changed in any condition;
  
```
---
## 📘 Type Conversion and coercion
Type Conversion when we manually convert From one type to another
```javascript
const year='2000';
console.log(year+23); //output 200023 in this case the value is not add because year is a string;

const year='2000';
console.log(Number(year)+23); //output 2023 in this case the value is add because Number convert the string into number
```
---

**Type coercion**
```javascript
console.log('25'+'25'+10) // output wll be 252510 because javascript can't convert it into number;

console.log(+'25'+25+'10')  //5010  +'25' attempts to convert the string '25' to a number using the unary plus operator +. It successfully converts '25' to the number 25. 

console.log('25'-'5'-'10') //10 why because the javascript auttomatcal convert the nto number when it is a **-** function 

console.log('25'*'2') // // 50 because it convert it into number and multiply it
```
---
## 📘 DOM (Document Object Model)
Dom is stand for **Document object model** Structured representation Of Html Documents Allow Javascpit To access Html Elements And style Elements To Manipulate Them (change Text Html attribute  and even css Styles)
![Screenshot (223)](https://github.com/amandavid0032/Web-Development/assets/86879390/3b592518-8c55-4286-851b-7dc200a5c58d)
![Screenshot (225)](https://github.com/amandavid0032/Web-Development/assets/86879390/5d333f0c-d9fb-4ad0-a0ce-e0d140f89138)
![Screenshot (224)](https://github.com/amandavid0032/Web-Development/assets/86879390/77c850f7-1e2e-47a5-9fe9-6af5c7d6f37b)
---
## 📘 Handling Event Listener And  Implementation The Game Logic
```javascript
// know we add a guess number in this code every time when the user predict the number its garneted a  new random number
//  For Random Number we use Match.random()*20 method it give random number every time between 0 to 20 and
// soo on and random give a number in Decemail and convert to decemail into number we use trunc method
let scretNumber = Math.trunc(Math.random() * 20) + 1;
let score = 20;
let highscore = 0;

// Message function
let displayMessage = function (message) {
  document.querySelector(".message").textContent = message;
};
// Event code where the code is start
document.querySelector(".check").addEventListener("click", function () { // for Event addEvent is used
  const guess = Number(document.querySelector(".guess").value);
  console.log(guess, typeof guess);

  //if  there is no input in field
  if (!guess) {
    displayMessage("No number");
  }

  //when palyar guess the right number
  else if (guess === scretNumber) {
    displayMessage("Congurets its Right Number");
    score++;
    document.querySelector(".number").textContent = scretNumber;
    document.querySelector("body").style.backgroundColor = "Green";
  }

  // High socre
  if (score > highscore) {
    highscore = score;
    document.querySelector(".highscore").textContent = highscore;
  }
  // If guess is wrong
  else if (guess !== scretNumber) {
    if (score > 1) {
      displayMessage(guess > scretNumber ? "number to high" : " To low");
      score--;
      document.querySelector(".score").textContent = score;
    } else {
      displayMessage("you Lost the game");
      document.querySelector(".score").textContent = 0;
    }
  }
});

// Again Button 
document.querySelector('.again').addEventListener('click',function(){
  score =20;
  scretNumber =Math.trunc(Math.random()*20)+1;
  displayMessage('Start Guessing...');
  document.querySelector('.score').textcontent =score;
  document.querySelector('.number').textContent='?';
  document.querySelector('.guess').textContent='';
  document.querySelector('body').style.backgroundColor=' #333';
})
```
---
## 📘 This Keyword 
**this keyword/variable**: Special variable that is created for every execution context (every function). Takes the value of (point to) the "owner" of the function in which this keyword is used.<br>
this is Not static. it depends on the how the function is called, and it's value is only assigned when the function actually called.

**Method** this=object that is called the method.<br>
**Simple Function call** this =undefined <br>
**Arrow Function** this  =<this surrounding function(lexical this) > arrow function don't get own this.<br>
**Regular Function** this is undefine when this is in side a method and inside a regular function call which this is clearly is that this keyword is undefine <br>
**Event Listener** this=DOM element that the handler is attached to
```javascript
'use strict';
console.log(this); // "this" is defined in this 

function call(birthyear){
    console.log(2010-birthyear);
    console.log(this); // "this" is not defined in this function

}
call(200);

function Person(name) {
  this.name = name;
}

const person1 = Person('Alice'); // Error in strict mode, "this" is undefined

//Arrow Function 
const name=f=>{ //arrow function has no it's own this keyword it's use lexical environment this keyword
  console.log(2020-f);
console.log(this);
}
name(2010);
```
```javascript

const name = {
  year: 2000,
  call: function () {
    console.log(this);
    console.log(2020 - this.year);
  },
};
name.call(); //In this keyword represenrt to name 
const aman = {
  year: 2017,
};
aman.call = name.call;
aman.call(); //In this keyword represemt to the aman 

```
---
## 📘 Primitives vs. object
![Screenshot (229)](https://github.com/amandavid0032/Web-Development/assets/86879390/b2e70432-19c8-4125-8a2f-329acf3b4c3f)
```javascript
// primitive value which contain single value 
let name='david';
const aname=name;
name='aman';
console.log(name,aname);


//object Wich contain multiple values
const david={
  firstname:'aman',
  lastname:'kondal',
  age:22,
}
const davidafter=david;
davidafter.lastname='david';
console.log(davidafter); 

//copy of the object and but it can't access the  
const aman={
  firstname:'aman',
  lastname:'David',
  age:'23',
  family:['aman','david','deep']
}

const fname=Object.assign({},aman);
fname.lastname='aman';
aman.family.push('vishal')
aman.family.push('simgh')
console.log('before change',aman)
console.log('after change',fname)
```
--- 
## 📘 Destructuring
 Destructuring is a feature in JavaScript that allows you to extract values from objects or arrays and assign them to variables in a more concise and convenient way. <br>
**1. Example --> Array**= The Oder is Element  matter in this 
```javascript
const resturent={
    name:'India Resturent',
    location:'Punjab chandighar,sec 13 near awm park',
    category:['Punjabi','chines','veg','non-veg'],
    startmenu:['breakfast','lunch','dinner'],
    mainMenu:['pizza','pasta','rita'],
    oder: function(startindex,mainIndex){
        return[this.category[startindex],this.startmenu[mainIndex]]
    }
};
let [first, ,Third]=resturent.category          // In this the oder is matter if we don't want to access the second element we just need to don't write that element.
console.log(first,Third);                   

//switching variables
const temp =first;
first=second;
second=temp;
console.log(first,second);

//Receving to value from a function
const[startindex,mainIndex]=resturent.oder(2,0);
console.log(startindex,mainIndex);
```
**2. Example --> Object Destructuring:** In object Oder of Element is don't matter
```javascript
"use strict";
const resturent = {
  name: "India Resturent",
  location: "Punjab chandighar,sec 13 near awm park",
  category: ["Punjabi", "chines", "veg", "non-veg"],
  startmenu: ["breakfast", "lunch", "dinner"],
  mainMenu: ["pizza", "pasta", "rita"],
  openingHours: {
    thu: {
      open: 12,
      close: 7,
    },
    fri: {
      open: 12,
      close: 7,
    },
    satu: {
      open: 12,
      close: 7,
    },
    sunday: {
      open: 12,
      close: 7,
    },
    mon: {
      open: 12,
      close: 7,
    },
  },
  oder: function (startindex, mainIndex) {
    return [this.category[startindex], this.startmenu[mainIndex]];
  },

  oderDelivery: function ({ startindex, mainIndex, time, adress }) {
    console.log(`oder resived! ${this.startmenu[startindex]} and ${this.mainMenu[mainIndex]} adress ${adress}`);  }
};
resturent.oderDelivery({
  time: "22.30",
  adress: "punab patiala",
  mainIndex: 2,
  startindex: 1,
});

//Destructing the object
const { name, openingHours, category } = resturent;
console.log(name, openingHours, category);

const { name: resutrentname, openingHours: hours } = resturent;
console.log(resutrentname, hours);

//Default values
const { menu = [], startmenu: start = [] } = resturent;
console.log(menu, start);

//Mutating variables
let a = 222;
let b = 444;
let c = 345;
const obj = {
  a: 1,
  b: 2,
  c: 3,
};
({ a, b, c } = obj);
console.log(a, b, c);

//Nested Objects
const {
  fri: { open, close },
} = openingHours;
console.log(open, close);
```
---
## 📘 The Spread Operator(...)
 The spread operator (...) is a powerful and versatile feature in JavaScript. It can be used in various contexts to perform different operations, such as spreading elements from an iterable, copying arrays or objects, and more.
```javascript
//array
//You can use the spread operator to "spread" the elements of an iterable (like an array or string) into another array or function argument.
const arr=[1,2,3,4,5];
console.log(...arr); //You can also make a sallow copy of an array
const newarr=[...arr,8,6,6,64,34]; 
console.log(newarr);
// add new value in array
const newMenu=[...resturent.mainMenu,'Aman'];
console.log(newMenu);

//copy array 2 or marging
const newa=[...resturent.mainMenu,...resturent.startmenu];
console.log(newa);

// Iterables: Array,Strngs,maps,sets.Not Objects.
const str = "Aman David";
const latter = [...str, "", "j", "o"];
console.log(latter);
console.log(...str);

const iterables = [
  prompt("let's make pasta! ingredient 1?"),

  prompt("ingredient 2?"),
  prompt("ingredient 3?"),
];
console.log(iterables);
```
---
## 📘 Rest Pattern
```javascript

//array because it make a varibale a,b and the other remaning element of the array putt into the new Array  
//Rest because it is on the Right side of the = operator
const [a,b,...other]=[1,2,3,4,5,6,7,'Aman'];
console.log(a,b,other)

// add new Ingredient and then other are create new array 
resturent.oderPiza('mashroom','onain','corn','pinner','cicken');
resturent.oderPiza('mashrom');


const add=function(...number){
  let sum=0;
  for(let i = 0; i < number.length;i++)
  sum +=number[i];
  console.log(sum);
};
add(2,3);
add(5,7,6,8);
add(8,2,5,7,23,45);

const x = [100,50,200];
add(...x);
```
---
## 📘 New Way to write a Function
```javascript
//also Write an object outside of the object and access in side the object
odds= {
  team1: 1.33,
  x: 3.25,
  team2: 6.5,
};
const game = {
  team1: "Fcb",
  team2: "Real Madrid",
  players: [
    [
      "Lionel Messi",
      "Xavi Hernandez",
      "Andres Iniesta",
      "Carles Puyol",
      "Ronaldinho",
      "Samuel Eto'o",
      "Pep Guardiola",
      "Dani Alves",
      "Deco",
      "Rivaldo",
      "zaltan",
    ],
  ],
  score: "4:0",
  scored: ["Messi", "Messi", "Zaltan", "xavi"],
  date: "Nov 9Th,2015",
  odds,  // outside of the object
};

// Give full list of array
const item=[...game.players];
for(let list of item.entries() )
 console.log(...list);


 for(const[i,el]of item.entries()){
  console.log(`${i+1}:${el}`);
 }
```
---
## 📘 Other data-structure (ES6)
* A collection of unique values, so that means that a set can never have any duplicates. (its kind of array not exactly array)<br>
* Actual use is to remove duplicate values from arrays.<br>
* In set order does not matter, hence we cannot access values by using index. only use to check the values exist or not.
Set are iterable.
```javascript

```

 


 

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
document.querySelector('.check').addEventListener('click',function(){
console.log(document.querySelector('.guess').value);
document.querySelector('.message').textcontent='Corret Number';
})

// so in this function document.querySelector('.check') . operator is used for select the class and addEent is used for perform the event on specifc class And .textcontent is used to outoput in where you perfrom with the help of class  
```
```javascript
// know we add a guess number in this code every time when the user predict the number its garneted a  new random number

const Secretnumber=Match.trunc(Match.random()* 20)+1;  // output Match random give a random number every time in between 1 to 20 a and soo many (1.727543074566893) it is a method And Trunc convert decimal numbers into Number.

//Now it time for logical based of the code 
if(!guess){

 }

```




 


 

Welcome to the JS-UI5-Scholars-Training wiki!

# JavaScript

## 1. introduction
* JavaScript to program the behavior of web pages
* JavaScript is most commonly used as a client side scripting language. This means that JavaScript code is written into an HTML page. When a user requests an HTML page with JavaScript in it, the script is sent to the browser and it's up to the browser to do something with it.
* JavaScript can load content into the document if and when the user needs it, without reloading the entire page — this is commonly referred to as Ajax.

The fact that the script is in the HTML page means that your scripts can be seen and copied by whoever views your page. Nonetheless, to my mind this openness is a great advantage, because the flip side is that you can view, study and use any JavaScript you encounter on the WWW.
objects

## 2. Basic Syntax
* ### Data Types
**The ECMAScript standard defines six data types:**

_Six data types that are primitives:_
1. Boolean
2. Null
3. Undefined
4. Number
5. String
6. Objects

* ### Variables & Operators

```
var x, y;          // How to declare variables
x = 5; y = 6;      // How to assign values
z = x + y;         // How to compute values
````
JavaScript is a loosely typed or a dynamic language. Variables in JavaScript are not directly associated with any particular value type, and any variable can be assigned (and re-assigned) values of all types:
```
var foo;         // foo is undefined
var foo = 42;    // foo is now a number
var foo = 'bar'; // foo is now a string
var foo = true;  // foo is now a boolean

var foo = {firstName:"John", lastName:"Doe"};    // Object
````
### Let Vs Var
**let helps us create block scoped objects whereas var creates global objects**
```
q.sc = function(){
 let l = "outer let l"; 
        i = "outer i"
 function z(){
        let afsar = "inner let r";
        t = "inner t"
        console.log(l);
        console.log(i);
        console.log(afsar);
        console.log(t);
 };z();
console.log("\n"+l);
        console.log(i);
        console.log(t);
        
        console.log(afsar);
}
````
**Operator**
<pre>+	Addition
-	Subtraction
*	Multiplication
/	Division
%	Modulus (Remainder)
++	Increment
--	Decrement</pre>

* ### Conditions
<pre>if( cond<sup>n</sup> ){
     //statements
}else  if ( cond<sup>n</sup>){
     //statements
}else { // stmt }</pre>
* ### Loops
<pre>
while( cond<sup>n</sup> ){
     //stmt
}</pre>
<pre>
do{
     //stmt
}while( cond<sup>n</sup> )
</pre>
</pre>

<pre>
for(initial<sup>n</sup> ; cond<sup>n</sup>; updat<sup>n</sup>; ){
    //execu<sup>n</sup>;
}
</pre>
<pre>

</pre>

* ### Arrays
````
//declaration
var arr = ["farhan","raju", "chatur", "rancho"];
````
**iterating through Array**
```
arr.forEach(printFun);
function printFun(arr){
console.log(arr);
}
````
**some functions**
* arr.toString()
* arr.join()
* arr.pop()
* arr.push()
* arr.splice(removefromindex,numberOfElements)
* arr.splice(insertionIndex,removalCount,elementsToInsert)
* arr.concat(arr2,arr3,...n)

### typing Challange Program
```
<!DOCTYPE html>
<html>
<body>

<h1> Challenge Accepted?</h1>    
<button onclick="myVar=setInterval(typeWriter,50)">Yes</button>
<p id="demo"></p>

<script>
var i = 0;
var txt = 'Hey, Come on! Show me if you can type faster than me :-)';
var speed = 60;
var myVar;
function typeWriter(){
	if(i< txt.length){
	document.getElementById("demo").innerHTML += txt.charAt(i);
	i++	
	}
	else{
		clearInterval(myVar);
	}

}
</script>

</body>
</html>
````

### Event and Event Handler
```
Event and Event Handler:
      Define function simply
Add click event handler on any item dynamically.
element.addEventListener("click", myFunction);

Remove event handler:
element.removeEventListener("mousemove", myFunction);
````

### Event : Doubble Click
```
<!DOCTYPE html>
<html>
<body>

<H3>Change the text of Button on double click!</H3>

<button id="demo">Double-click me.</button>

<script>
document.getElementById("demo").addEventListener("dblclick", function(){myFunction(10)});

function myFunction(x) {
    document.getElementById("demo").innerHTML = "I was double-clicked! with value of x= " + x;
}
</script>

</body>
</html>
````

***

## Objects In detail
**An object is an unordered list of primitive data types (and sometimes reference data types) that is stored as a series of name-value pairs. 
Each item in the list is called a property (functions are called methods).**

### Objects are Variables Containing Variables 
``` 
var rand = "value"; 
````	
### Sample JavaScript Object
```
var myFirstObject = {
           firstName: "Gabbar", 
           lastName: "Singh"
};
````

### Objects Are Mutable	
```			
var person = {
       firstName:"Arjun", 
       lastName:"Reddy", 
       profession:"surgeon"
}

var x = person;
x.profession= ""Unemployed"";           // This will change both x.professionand person.profession"""		
````
### creating multiple objects	
```	
var emp1 = {};
        emp1.firstname = "charith";
        emp1.lastname = "reddy";
        emp1.gender = "male";
        emp1.designation = "Developer";
var emp2 = {};
        emp2.firstname = "Veera";
        emp2.lastname = "Raghavan";
        emp2.gender = "male";
        emp2.designation = "Senior Developer";
var emp3 = {};
        emp3.firstname = "Vanita";
        emp3.lastname = "Bhat";
        emp3.gender = "Female";
        emp3.designation = "Manager";	
````

***

## Functions 
### Better Way Of Creating Multiple Objects With Same Template
```
function emp(fname,lname,gender,designation){
        var emp1 = {};
        emp1.firstname = fname;
        emp1.lastname = lname;
        emp1.gender = gender;
        emp1.designation = designation;
                return emp1;
}

var z = new emp("Arjun","Reddy","Male","surgeon")
````		
### Introduction To Constructor Function
```
function emp(fname,lname,gender,designation,salary){
       
        this.firstname = fname;
        this.lastname = lname;
        this.gender = gender;
        this.designation = designation;
        this.salary = salary
}
````
### Generator Functions
```
function* generator(i) {
  console.log("i'm covered");
    console.log("i'm covered no matter what");
  yield i;
  yield i + 10;
}

var gen = generator(10);

console.log(gen.next().value);
// expected output: 10

console.log(gen.next().value);`
// expected output: 20

````
### function.call() //making 'this' to point to our object or scope
```
var person = {
    fullName: function() {
        return this.firstName + " " + this.lastName;
    }
}
var person1 = {
    firstName:"John",
    lastName: "Doe",
}
var person2 = {
    firstName:"Mary",
    lastName: "Doe",
}
person.fullName.call(person1); //call(object,"other objects","other objects")
````
### function.apply() // simialr as call(), 
```
var person = {
    fullName: function() {
        return this.firstName + " " + this.lastName;
    }
}
var person1 = {
    firstName:"John",
    lastName: "Doe",
}
var person2 = {
    firstName:"Mary",
    lastName: "Doe",
}
person.fullName.apply(person1); //apply(object,[array of objects])
````
### Getter and Setter Functions : works as visible attributes of an object
```
var person = {
    firstName: 'J',
    lastName: 'D',
    get fullName() {
        return this.firstName + ' ' + this.lastName;
    },
    set fullName (name) {
        var words = name.toString().split(' ');
        this.firstName = words[0] || '';
        this.lastName = words[1] || '';
    }
}

person.fullName = 'Jagga Daaku';
console.log(person.firstName); 
console.log(person.lastName);
````
**doing the same thing using Object.defineProperty**
```
var person = {
    firstName: 'Arjun',
    lastName: 'Reddy'
};

Object.defineProperty(person, 'fullName', {
    get: function() {
        return firstName + ' ' + lastName;
    },
    set: function(name) {
        var words = name.split(' ');
        this.firstName = words[0] || '';
        this.lastName = words[1] || '';
    }
});
````
### Closure Functions | Private Variables
```
var person = function () {

  var fullName = "A B";

  return { 
    setFullName : function (name) {
      fullName = name;
    },
    getFullName : function () {
     return fullName; 
    }
  }; 
}();
````
### Making Object from one Constructor Function Type Alter Objects of Another Function
**emp Constructor Function**
```
function emp(fname,lname,gender,designation,salary){
       
        this.firstname = fname;
        this.lastname = lname;
        this.gender = gender;
        this.designation = designation;
        this.salary = salary;        
        this.promote=function(){
              this.salary += 10000
        }
}
````
Objects Using emp Constructor Function
```
var a = new emp("raju","rastogi","male","engineer",10000);
var b = new emp("farhaan","qureshi","male","wildlife photographer",5000);
````
**mgr Constructor Function**
```
function manager(name){
this.name = name
}
````
**Objects Using emp Constructor Function**
```
var boss= new manager("DK Bose");
````
**assigning emp's promote function to boss using emp's object 'a'**
```
boss.promote = a.promote;
```
**trying to call 'promote' function from mgr**
```
boss.promote(); //dosen't work since 'this.salary is not an attribute in mgr'

boss.promote.call(b); //works since 'this.salary' refers to object b's salary as we passed it using call() or apply()

````
**hence, the manager can increase the salary of employee's now**

***

## Some Hacks
### Iterating Through Arrays
```
var numbers = [4, 9, 16, 25];
numbers.forEach(myFunction);

````

### Printing Dynamic Values Within Strings
```
var z = function(val){
        var a = function(x){
                console.log(`printing number ${x}, ${val}`)
        }
        a(9); 
}

z(1234); 

````
### Short Hand Properties
**[Complete Guide](https://www.sitepoint.com/shorthand-javascript-techniques/)**

## Prototypes In JavaScript
### these images should remind you guys everything we discussed regarding Prototypes
**use the dot(.) operator wisely and you'll be able to traverse through through the entire diagram below**
![](https://image.ibb.co/fP8VOK/Screenshot_348.png)

**Achieving Inherritance Like Functionality In Javascript Using Prototypes**
![](https://image.ibb.co/jNZ4iK/Screenshot_349.png)



  

1. Datatypes of the variable are defined at during the runtime, or defined by the value assigned at runtime 
var x = 'raja'  // datatype string 

x = 10 // datatype number 

2. Javascript primaraly has 3 types of  primitive datatypes 
  numeric
  string
  boolean

3. We also have something undefined 
where you declare a variable but not assigned any value to it 
var x; 
alert(typeof x) // undefined 


4. If we want to define absence of data where value is nighter a string or boolean or number then we can declare 
var x = null; 

typeof(null) // object


5. In Javascript we have only Two Scopes 

  Private 
  Global 


var x = 10;   //Global variable
console.log(x) //10
function f1(){
    var x = 20;  // private variable
    console.log(x) 
}

f1() //20

In order to conclude if that a varibale is global or private Javascript uses something called as lexical scope approch. 

That is depeding upon PHYSICAL position of variable declaration javascript decides is it private or public. 


6. If you dont declare varible in javascript and if you just assign a varible it becomes by default global and no lexical approch is respected

function f1(){
    x = 5; 
    console.log(x);
}

f1();
alert(x) // x becomes global variable 


to avoid this confusion 
javascript developers use "use strict";


7. In javascript variable declarations are hoisted 

alert(x); // undefined 
var x = 10; 


8. Closures 

Helps us to do two things 
- Helps us to Maintain state in javascript function 
- Helps us to access private variables 


function fun1(val1){
    var str = val1; // private variable 

var _getData = function(){
    return str; 
}

return {
    getData : _getData 
};

}
 

 var t = fun1('shiv');

 alert(t.getData());

  alert(t.getData());
   alert(t.getData());


9. IIFE 
Immediately Invoked function Expressions


(function(){

}());

10. this is window 



11. Classes are function 

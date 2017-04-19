Basic JavaScript Tutorial 


This tutorial is going to be a quick and basic tutorial on the console, operators and decision making used in Vanilla JavaScript.

JavaScript is a programming language that used for websites and apps. It is an essential skill for web designers, developers and software developers. JavaScript is used for making sites dynamic and move and come to life.

One of the first things to learn in JavaScript is to write to the console. The console is in your ‘inspect’ tool on a web page, but whatever you type in won’t actually appear on the page, just the console itself. To write to the console, right click and click ‘inspect’. Go to the console and you can type something here. To write to the console, you’ll have to use ‘console.log()’ and you will always have to end your statement with a semi colon. 

For example a quick message would be:
console.log(‘Good morning!’);

console.log() is also used in your code editor to write stuff to the page as well. I’m going to use Sublime Text3 for my examples for my code editor of choice. Using console.log() in your editor will still only display to the console. 

For your javascript to work in your HTML file, you will either have to be writing in a  <script> tag which usually goes at the end of your file right before the closing body tag, or you write the source your JavaScript file and work in a separate file for your JS. 

To write in a script tag in the HTML file, simply just type your JS tags like this:
	
<script type="text/javascript">
  
 — —— type javascript code here ———
</script>

To source your JS file, first make a new folder and name it ‘js’ in your main directory. This is where all your JS files go into. So you should have your index.html, then your css folder and your js folder. Inside your index.html, at the bottom right before your closing body tag, you’ll source your JS file like this:

<script src=“js/main.js”></script>

Now that we have our JS and HTML files set up we can have more fun with JS! Next we’re going to learn how to target items using their id’s and classes. The method ‘document.querySelector()’ is used to target a element that has that class name. If you wanted to target a <p> that had a class of paragraph from the HTML such as: <p class=“paragraph”>lorem ipsum</p> then you would use the method:

document.querySelector(‘.paragraph’);

if you wanted to add something like a background color then you could do this:

document.querySelector(‘.paragraph’).style.backgroundColor = “blue”; and that would add a blue background to the text. 

There is also the method document.getElementById which would grab the item’s id. It works the same way as the querySelector but just uses the id and not the class. 

The next topic will be decision making but before we get to that, we’re going to go over the operators that JS uses. In these examples we’re going to use strings and numbers. Strings are series of characters that are container in quotations. Such as “Wolf”. 

var is used for variable. If you want to make x a variable, then you would call it ‘var x’ and then give it a value. 


Arithmetic Operators:

 is  addition
is subtraction 
 is multiplication
/   is division
%  is division remainder 
++ is an increment which is plus 1.
- - is a decrement which is minus 1.

Assignment Operators:

For an example to show these operators we’re going to use x and y for examples. Let’s make x = 2 and y = 19

= operator. The = just means something is equal to something else. So x = y, so x = 19.
+= means it adds a value. x += y means 2 + 19 which would be 21.
-= means it subtracts the value. x -= y would be -17.
*= means it multiplies. x *= y would be 38.
/= means it divides. x /= y would be 0.105.

Comparison Operators:

= was where something was just equal to something else.
== means equal in value. If x is 2 and you say x == 10, then returns false.  
=== means it’s equal in value AND equal type. If x is 2 and you say x === “2” that is false, but x === 2 is true because a number isn’t a string. 

!= means unequal. If x = 2, then x!= 10. 
!== means not equal in value OR type. So if x = 2, then x !== “10” and x!== 10.
> means greater than. So if x = 2, then x > 5 would be false. 
< means less than. So if x = 2, then x < 5 would be true. 
>= means equal to or greater than. If x = 2, then x >= 5 would be false. 
<= means equal to or less than. If x = 2, then x <= 5 would be true. 

Logical Operators:

&& means and.
| | means or.
! means not.


Conditional Statements:

var num1 = 8;
var num2 = 8;

if(num1 < num2){
	console.log(num1 + "is greater than " + num2);
	
}else{
console.log(num1 + " is less than " + num2);

}

Decision Making - if/else statements.

if/else statements are pretty straight forward. Typically they’re used for: if something is equal to something then do this, else do this. The ‘if’ condition is a block of code that will execute if the condition is met. The ‘else’ is a block of code that executes if the condition is false. 



Example:

if (hour < 18 ){
    var greeting = “Good day”;
}else{
    var greeting = “Good evening”;
}


OR

 var age = 14;
         
      if( age > 14 ){
               console.log(“Qualifies for driving");
      }else{
	  
	console.log(“Not qualified for driving”);
}

If/else statements can be used for much, much though. For pictures that have links to show the image, you can use if/else statements to stay something like if the image is shown to have an option to hide the image. 

Thank you for looking at my simply little tutorial for JavaScript. I’m still learning it and there’s a lot more to cover, but this was just a little basic tutorial to show you what JavaScript is like!
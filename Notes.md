Variables

	• let num = 1; let num = 2  - this is not allowed - error saying num is already defined
	• Var num =1 ; var num1  - this is allowed
	• Variable names can have chars, nums but cannot start with num. $ and _ are the allowed special chars
	• Const -> cannot change value  - if try to change, error: 
	Assignment to constant variable
	
	Var - allows re declare and update
		If declared within a block, it is still accessible outside the block where it is declared
	Let - don’t allow declare but allows update
		Not accessible outside the block where it is declared
	Const - don’t allow re declare and don’t allow update
		Not accessible outside the block where it is declared
		Initialization is mandatory

Data type

<img width="435" height="356" alt="image" src="https://github.com/user-attachments/assets/bae982b2-4000-4f7b-8b26-ef1fb7606407" />

	Escape sequence - \
	
	Let bool = true
	Console.log (typeof bool) -> boolean - it return datatype
	
	Let user
	Console.log(typeof user) -> return undefined
	
	Let user = null
	Console.log(typeof user) -> return object
	
	5/0 -> return Infinity
	-5/0 -> return -Infinity
	5/"abc" -> retun NaN -> Not a number
	Typeof 5/"abc" -> returns number . Which means type of NaN -> will return number
	
	
	Primitive data type object - Number, String, Boolean
				Types - number, string, boolean
				
	
	
	Inside conditional block, the curly braces are mandatory for multiple line of codes and optional for single line.
<img width="715" height="577" alt="image" src="https://github.com/user-attachments/assets/e0de4cf2-7c38-44f8-a761-dcef3ea2ae9f" />

	Ternary operator:
	
	let num1 = 8
	result = num1%2===0 ? "even": "odd"
	console.log(result)
	
	
	Template literal:
	
	console.log(`The given number ${num1} is ${result} number`);
	 --> The given number 8 is even number
	
	
	console.log(`multiple lines
	    can be printed using 
	    template literal`)
	
	--> multiple lines
		    can be printed using 
		    template literal
		
	Switch(variable){
	Case "":
		----
		Break;
	Case "":
		----
		Break;
	Default:
		----
	}
	
	While(condition) {}
	
	Do
	{}while(condition)

	For loop:
		In for loop all three blocks in initialization is optional.
		//below will work
		For(;;){
		----
		}
		
	parseInt("4") -> returns 4
	parseInt("12abc") -> returns 12
	parseInt("bc12") -> returns NaN
	
	Complex objects:
	
	
	If ? Is available, no error will be pronted in the console. It will just print undefined
	
	Delete properties:
	
	
	
	Print all keys
	
	
	
	
	
	
	Simple function:
	Funciton greet(){
	Console.log("hello")
	}
	
	JD treats function as on object
	
	Function expression:
	
	
	
	In the above example, console.log(sum) - prints -> Function: add
	
	Default value in a fucntion:
	
	
	
	Arrow functions:
	
	
	Functions with one line
	Note: no need to mention return statement also
	
	
	Object method:
	
	
	Constructor:
	Start with a caps as good practice
	
	
	
	
	Arrays:
	
	Out of index is returned as undefined in JS
	Let name = ['a', 'b']
	Name.push('c')
	Name[3]='d'
	Diff data type can be stored I same array
	
	
	
	
	
	Let data = [2,3,4,5]
	Data.push(6)  -> adds at the end
	Data.pop()     -> removes at the end and returns the removed value
	Data.shift()     -> removes from first, shifts all elements to left and returns the removed first value
	Data.unshift(9) -> add an element at first and shift everything to right
	Data.splice(2)   -> removes everything after index 2
	Data.splice(2,1) -> removed 1 element after index 2
	Data.splice(2,1, 10) -> removed 1 element after index 2 and insert 10 after index 2
	
	Push, shift, unshift, splice - can handle multiple elements also and another array also
	
	
	
	
	Below for off loop prints all values even though it is empty:
	
	let data = []
	data[0] = 5
	data[99] = 99
	for(let val of data)
	    console.log(val);
	Output:
	5
	undefined
	undefined
	Undefined
	-------
	-------
	-------
	-------
	99
	
	
For in loop prints only valid keys:

for (let key in data)
    console.log(key)
Output:
0
99

Arrau destructuring:




In the above example, if 2 commas are not given, the fourth element from array will be assigned to d

Swap values:


String to array using slplit() function:



"…"
…d assigns all the remaining elements to d



ForEach in array:

let nums = [3,5,6,2,8]
nums.forEach(num=>
{
    console.log(num);
    
}
)

For each accept, three params also. The index and array also.


Prints only even number using filter:
let nums = [3,5,6,2,8]
nums
.filter(num => num%2===0)
.forEach(num=>
{
    console.log(num);   
}
)

Prints double of even number using map and filter:
let nums = [3,5,6,2,8]
nums
.filter(num => num%2===0)
.map(num => num*2)
.forEach(num=>
{
    console.log(num);   
}
)

Prints sums of double of even number using map and filter and reduce:
Reduce returns only one value
let nums = [3,5,6,2,8]

Let sum = nums
.filter(num => num%2===0)
.map(num => num*2)
.reduce((num1, num2)=> num1+num2)

Set:
Set is an object
Only unique objects, 
keeps the order of insertion unlike in java
Accepts different datatypes in same set







Maps:

Duplicte keys not allowed
	When try to add it will replace the the existing value of key








Print map:


In foreach, the first param should be value and 2nd param should be key:



Stack overflow error - Maximum call stack size exceeded 
<img width="917" height="12079" alt="image" src="https://github.com/user-attachments/assets/6aeb22aa-c671-419f-8f64-839ad53b3175" />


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
<img width="751" height="1236" alt="image" src="https://github.com/user-attachments/assets/c97db312-0eac-419a-a59d-665cc904d61f" />

	Print all keys
	
	
	
	
<img width="818" height="720" alt="image" src="https://github.com/user-attachments/assets/bfc5efe7-fe4e-4e68-8979-d96803f493a6" />



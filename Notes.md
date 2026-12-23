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

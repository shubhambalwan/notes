# notes

## Strucure of C program
- A C program is divided into 6 main sections:
	1. Documentation
	2. Link
	3. Definition
	4. Global Declaration
	5. main() Function
	6. Subprogram

```
// Documentation Section
// Program to calculate the area of a circle

// Link Section
#include<stdio.h>

// Definition Section
#define PI 3.14

// Global Declaration Section
float area;
float calculateArea(float r);

// main() function section
int main() {
	float radius = 5.0;
	area = calculateArea(radius);
	return 0;
}

// Subprogram Section
float calculateArea(float r) {
	return PI * r * r;
}
```
---

## Basic Data Types
- Basic:
	1. int -> for Whole Numbers : 1 byte
	2. char -> Single Characters : 4 bytes
	3. float -> Decimal Numbers (single precision) : 4 byte
	4. double -> Decimal Numbers (higher precision) : 8 bytes
	5. boolean -> True or False Values : 1 byte

=> we can use `sizeof()` to check the actual size of the variable or data type.

- Fixed Width Integers:
	1. int`x`_t -> here `x` is the desired size of integer.
			example: `int8_t` is 8 bits in size.

	2. uint`x`_t -> here `x` is the desired sized of unsigned integer.
			example: `uint32_t` is 32 bits in size.

- **Data Type** : Determines the type of data a variable can store, its size, range and operations.

---

## Declarations and Initializations
- Declaration: It means creating a variable by specifying its data type and name.
			Syntax : `data_type variable_name;`

- Initialization: It means assigning an initial value to a variable.
			Syntax : `data_type variable_name = value;`

- Assignment after Declaration : assigning value after declaring the variable.
			Syntax : `data_type variable_name; variable_name = value;`

- Multiple Declaration and Initalization: 
			Syntax : `data_type var1, var2, var3;` 
			Syntax : `data_type var1=value, var2=value;`

---

## Constants
- It is a value that cannot be changed during program execution.
- Two common ways to define constants:
	1. Using `const`: It makes a variable read-only.
					 It must be initalized when declared.
			Syntax : `const data_type variable_name = value;`

	2. Using `define`: It is preprocessor directive used to define synbolic constants.
					  The preprocessor replaces the name with its value before compilation.
				      It has no data type.
			Syntax : `#define const_name value`

---

## Operators and Expressions
#### Operator
- A symbol that performs an operation on one or more values.
- Arithmatic Operators: Used to perform mathematical operations.
	=> + , - , * , / , %

- Relational Operators: Used to compare two values. The result is either `1` or `0`.
	=> == , != , > , < , >=, <=

- Logical Operators: Used to combine or reverse conditions.
	=> && (Logical AND) , || (Logical OR) , ! (NOT)

- Bitwise Operators: Used to perform operations directly on individual bits of integers.
	=> & (Bitwise AND) , | (Bitwise OR) , ^ (Bitwise XOR) , ~ (Bitwise NOT)
	=> >> (Left Shift), << (Right Shift)

- Assignment Operators: Used to assign values to variables.
	=> = , += , -= , *= , /= , %=

- Conditional (Ternary Operator): Used as a short alternative to `if-else`.
	Syntax : `condition ? expression1 : expression2;` 

- Increment and Decrement Operator: Used to inc or decr a valiable's value by 1.
	=> Pre-increment (`++a`) : first increases value then uses it.
	=> Post-increment (`a++`) : first uses value then increases it.
	=> Pre-decrement (`--a`) : first decreases the value then uses it.
	=> Post-decrement (`a--`) : first uses the value then decreases it.

#### Expression
- A combination of variables, constants and operators that produces a result.

---

## Type Conversions
- It means converting a value from one data type to another data type.
- There are two types of Type Conversions:
	1. Implicit: The conversions performed automatically by the compiler.
				 Smaller data type is converted to Larger data type.

	2. Explicit: Manual Conversion of one data type to other using cast operator.
	   Syntax : `(data_type)expression` 

---

## INPUT/OUTPUT
1. printf() - Output Function : Syntax : `printf("string", variable)`
2. scanf() - Input Function : Syntax : `scanf("format_specifier", &variable)`
3. escape sequence - these are special characters used inside strings.

- Format Specifiers: These tell printf and scanf what type of data is being handled.
	1. %d - int
	2. %c - char
	3. %f - float
	4. %lf - double (used in scanf)
	5. %u - unsigned int
	6. %ld - long int
	7. %lld - long long int
	8. %x - dexadecimal
	9. %o - octal
	10. %s - string
	11. %p - pointer address

- Escape Sequenecs:
	1. \n - new line
	2. \t - horizontal tabs
	3. \b - backspace 
	4. \\ - backslash 
	5. \" - double quote
	6. \0 - null character

---

## Compound Statements
- They are also called block.
- It is a group of statements enclosed within curly braces `{}`, treated as a single statement.
- Syntax:
```
{
	statement1;
	statement2;
	statement3;
}
```

- Scope of Variables in Blocks: Variables declared inside a block are generally accessible only within that block.

---

## Conditional Statements
- these are used to make decision in a program based on conditions.

1. if Statement: executes a block of code only when the condition is true.
	Syntax : `if(condition){//statement}`

2. if-else Statement: used when there are two possible outcomes.
	Syntax : `if(condition){//block1} else{//block2}`

3. else-if Ladder: Conditions are checked from top to bottom. The first true block executes, and the remaining conditions are skipped.
	Syntax:
```
if (condition1) {
  // Statements
 } else if (condition2) {
  // Statements
 } else if (condition3) {
  // Statements
 } else {
  // Default statements
}
```

4. switch Statement: Used to select one block of code from multiple options based on the value of an expression.
	Syntax:
```
switch (expression) {
  case value1:
    // Statements
    break;
  case value2:
    // Statements
    break;
  default:
    // Default statements
}
```

---

## Loops
- Loops are used to execute a block of code repeatedly as long as a given condition is true.

1. while Loop: It checks the condition before executing the block of code.
	Syntax : `while(condition){//statements}`

2. do-while Loop: It executes the block first and checks the condition afterward.
	Syntax : `do{statements} while(condition);`

3. for Loop: It is generally used when the number of repetitions is known.
			 It contains three parts: initialization ; condition ; update
	Syntax : `for(initialization; condition; update){statements}`

4. Infinite Loop: It is a loop that continues executing indefinitely because its condition never becomes false.

- Early Exit: These are statements to control loop execution.

1. Break: Immidiately terminates the loop.
	Syntax : `for(initialization; condition; update){if(condition){break;} statements;}`

2. Continue: It skips the remaining statements in the current iteration and moves to the next iteration.
	Syntax : `for(initialization; condition; update){if(condition){continue;} statements;}`

---

## Jump Statments
- These are used to change the normal flow of program execution.

1. goto Statement: It transfers program control directly to a labelled statement within the same function.
	Syntax : 
```
	goto label; 
	// other statements
	label: 
		//statements
```

2. return Statement: It terminates the execution of the current function and optionally sends a value back to the calling function.
	Syntax : `return value;`

---

## Function 
#### Declaration
- It tells the compiler about a function's name, return type and parameters before the function is used.
- Syntax : `return_type function_name(parameter_types);`

#### Definition
- It contains the actual code that performs the task.
- Syntax : `function_name(parameter_types){//statements}`

#### Invocation
- It means executing a function by calling its name.
- Syntax : `function_name(arguments);`

#### Argument Passing
- It is also known as Call by Value.
- Function recieves a copy on original value.
- Syntax :
```
#include <stdio.h>

void change(int x) {
    x = 100;
}

int main() {
    int a = 10;

    change(a);

    printf("%d", a);

    return 0;
}
```

#### Recursion
- It is a process in which a function calls itself to solve a problem.
- It must have a base condition to stop recursion.
- Syntax :
```
#include <stdio.h>

int factorial(int n) {
    if (n == 1)
        return 1;

    return n * factorial(n - 1);
}

int main() {
    printf("%d", factorial(5));
    return 0;
}
```

#### Inline Functions
- It is declared using Inline keyword.
- It suggests that the compiler may replace a function call with the function's code to reduce function-call overhead.
- Syntax : `inline return_type function_name(parameters) {//Statements}`

#### Macro Function
- It is defined using `#define` preprocessor directive.
- They perform textual substitution before compilation.
- Syntax : `#define MACRO_NAME(parameters) expression`

---

## Storage Classes
- They define the scope, lifetime, visibility and storage duration of variables and functions.

1. auto: Default storage class for local variables.
		 Variables exist only while their block is executing.
		 Has block scope.
		 If not initialized, its value is indeterminate.
	Syntax :
```
int main() {
    auto int x = 10;
    printf("%d", x);
    return 0;
}
```

2. static: Retains its value throughout the entire program execution.
		   Initialized only once.
		   If not explicitly initialized, defaults to 0.
		   A local static variable retains its value between function calls.
	Syntax:
```
#include <stdio.h>

void count() {
    static int x = 0;
    x++;
    printf("%d\n", x);
}

int main() {
    count();
    count();
    count();

    return 0;
}
```

3. extern: Used to declare a global variable or function defined elsewhere.
		   Allows sharing variables between different parts of a program.
		   Does not create a new variable when referring to an existing external variable.
	Syntax:
```
#include <stdio.h>

int x = 100;  // Global variable

int main() {
    extern int x;
    printf("%d", x);

    return 0;
}
```

4. register: Suggests that a variable should be stored in a CPU register for faster access.
			 Mainly used for frequently accessed local variables.
			 The compiler may ignore this suggestion.
			 You cannot use the address-of operator (&) on a variable declared with register.
	Syntax:
```
int main() {
    register int i;

    for (i = 0; i < 5; i++) {
        printf("%d\n", i);
    }

    return 0;
}
```

5. thread_local: Used to create a separate copy of a variable for each thread.
				 Each thread gets its own independent variable.
				 The variable exists for the lifetime of that thread.
				 Introduced in C11 as `_thread_local`.
				 thread_local is also available through <threads.h> as a macro in C11 implementations that support it.
	Syntax:
```
#include <stdio.h>

_Thread_local int x = 10;

int main() {
    printf("%d", x);
    return 0;
}
```

---

## Scope and Lifetime
#### Scope of a Variable
1. Local Scope (Block Scope): A variable declared inside a block can only be accessed within that block.
	Syntax :
```
int main() {
    int x = 10;

    printf("%d", x);

    return 0;
}
```

2. Global Scope (File Scope): A variable declared outside all functions has file scope and can be accessed from its declaration to the end of the file, subject to linkage rules.
	Syntax :
```
#include <stdio.h>

int x = 100;  // Global variable

int main() {
    printf("%d", x);
    return 0;
}
```

3. Function Scope: It applies to labels used with goto.
	Syntax :
```
int main() {
    goto end;

    end:
    return 0;
}
```

4. Function Prototype Scope: It has scope only until the end of that function prototype.
	Syntax : `int add(int a, int b);`

#### Lifetime of a Variable
1. Automatic Lifetime: Variables are created when their block is entered.
					   They cease to exist when the block exits.
					   Applies to ordinary local variables.

2. Static Lifetime: Variable exists throughout the entire program execution.
					Retains its value between function calls.
					Applies to global and static variables.
	Syntax :
```
void count() {
    static int x = 0;
    x++;
    printf("%d\n", x);
}
```

3. Thread Lifetime: Variable exists for the lifetime of its thread.
					Each thread has its own separate copy.
					Used with `_Thread_local`.

---

## Header files and Modular Program Design
#### Header Files
- A header file contains declarations of functions, macros, constants, and data types that can be shared between multiple C programs.
- Syntax :
	-> myheader.h => `void hello();`
	-> myheader.c => `#include <stdio.h> void greet() { printf("Hello!");}` 
	-> main.c => `#include <stdio.h> #include "myheader.h" int main(){greet(); return 0;}` => `gcc main.c myheader.c -o main`

- Header Guards: It prevent the same header file from being included multiple times.
```
#ifndef MYHEADER_H
#define MYHEADER_H

void greet();

#endif
```

#### Modular Program Design
- It is the process of dividing a large program into smaller, independent parts called modules.
- Advantages
	1. Code Reusability: Modules can be reused in other programs.
	2. Easy Maintenance: Changes can be made to individual modules.
	3. Easy Testing: Each module can be tested separately.
	4. Readability: Code becomes easier to understand.
	5. Teamwork: Different programmers can work on different modules.

---

## One and Two Dimensional Arrays
#### One Dimensional Array(1D)
- It is a collection of elements of the same data type stored in a consecutive memory locations and accessed using single index.
- Syntax : `data_type array_name[size] = {element_1, element_2};`
- Syntax (accessing elements) : `array[element_position]` :: elements in array start from position 0.
- Array elements are stored in consecutive memory locations.

#### Two Dimensional Array(2D)
- It is an array arranged in rows and columns.
- Syntax : `data_type array_name[rows][columns] = {e1, e2},{e3, e4};`
- Syntax (accessing elements) : `array[element_position][element_position]`
- Elements are stored in row-major order, meaning all elements of the first row are stored first, followed by the second row.
- Address of an element is `Base + ((i*column) + j) * sizeof(type)`

---

## Sorting Algorithms
#### Bubble Sort
- It is a simple sorying algorith that arranges elements in ascending or decending order by repeatedly comapring adjecent elemens and swapping them if they are in wrong order.
- Working : 
	1. Compare two adjacent elements.
	2. If the first element is greater than the second, swap them.
	3. Move to the next pair.
	4. Repeat until the array is sorted.
	5. Afetr each pass, the largestunsorted element moves to the end.
- Time Complexity: 
	1. Best Case -> O(n)
	2. Average Case -> O(n^2)
	3. Worst Case -> O(n^2)
- Space Complexity: O(1)
- Example :
```
#include<stdio.h>

int main() {
	int a[] = {5, 4, 2, 9, 1};
	int n = 5, temp;
	
	for(int i = 0; i < n - 1; i++) {
		for(int j = 0; i < n - i -1; j++){
			if(a[j] > a[j + 1]) {
				temp = a[j];
				a[j] = a[j + 1];
				a[j+1] = temp;
			}
		}
	}
	
	printf("Sorted Array: ");
	
	for(int i = 0; i < n - 1; i++){
		printf("%d", a[i]);
	}

	return 0;
}
```


#### Selection Sort
- It is a sorting algorithm that repeatedly finds the smallest element from the unsorted part of an array and places it at the beginning.
- Working:
	1. Find the smallest element in the unsorted portion.
	2. Swap it with the first element of the unsorted portion.
	3. Move the boundary of the sorted portion one position forward.
	4. Repeat until the entire array is sorted.
- Time Complexity:
	1. Best Case -> O(n^2)
	2. Average Case -> O(n^2)
	3. Worst Case -> O(n^2)
- Space Complexity: O(1)
- Example:
```
#include<stdio.h>

int main() {
	int a[] = {6,4,3,5,1,7};
	int n = 6, min, temp;

	for(int i = 0; i < n - 1; i++) {
		min = 1;

		for(int j = i + 1; j < n; j++) {
			if(a[j] < a[min]) {
				min = j;	
			}
		}
		
		temp = a[i];
		a[i] = a[min];
		a[min] = temp;
	}

	printf("Sorted Array: ");
	for(int i = 0; i < n; i++) {
		printf("%d", a[i]);
	}

	return 0;
}
```


#### Insertion Sort
- It is a sorting algorith that buildsd a sorted array one element at a time by inserting each element into correct position.
- Working:
	1. Assume the first element is aleadysorted.
	2. Pick the next element (called the key).
	3. Compare the key with the elements before it.
	4. Shift larger elements one position to the right.
	5. Insert the key into its correct position.
	6. Repeat until the array is sorted.
- Time Complexity:
	1. Best Case -> O(n)
	2. Average Case -> O(n^2)
	3. Worst Case -> O(n^2)
- Space Complexity: O(1)
- Example:
```
#include <stdio.h>

int main() {
	int a[] = {7, 3, 5, 1, 8, 2, 4};
	int n = 7, key, j;

	for(int i = 1; i < n; i++) {
		key = a[i];
		j = i - 1;

		while(j >= 0 && a[j] > key) {
			a[j + 1] = a[j];
			j--;
		}

		a[j + 1] = key;
	}

	printf("Sorted Array: ");
	for(int i = 0; i < n; i++) {
		printf("%d", a[i]);
	}

	return 0;
}
```

---

## Searching Techniques
#### Linear Search
- It is a searching technique that checks each element of an array one by one until the required element is found or the array ends.
- Working:
	1. Start fron the first element.
	2. Compare each elemen with the seach key.
	3. If it matches, return its positions.
	4. If no element matches, return `-1` (not found).
- It works on both sorted and unsorted array.
- Time Complexity:
	1. Best Case -> O(1)
	2. Average Case -> O(n)
	3. Worst Case -> O(n)
- Space Complexity: O(1)
- Example:
```
#include <stdio.h>

int main() {
	int a[] = {10, 20, 30, 40, 50};
	int n = 5, key = 30, found = -1;

	for(int i = 0; i < n; i++){
		if(a[i] == key) {
			found = i;
			break;
		}
	}

	(found != -1) ? printf("Found at %d", found) : prinf("Not found");

	return 0;
}
```
#### Binary Search
- It is a searching algorithm used to find element in a sorted array by repeatedly dividing the sorted array into two halves until the required element is found or the search space becomes empty.
- Working:
	1. Set `low = 0` and `high = n - 1`.
	2. Find the middle index using `(mid = low + high) / 2`.
	3. Compare the middle element with the search key.
	4. If it matches, return its position.
	5. If the key is greater, search the right half `low = mid + 1`.
	6. If key is smaller, search the left half `high = mid - 1`.
	7. If no element matches, return `-1` (not found).
- It only works on sorted array.
- Time Complexity: 
	1. Best Case -> O(1)
	2. Average Case -> O(log n)
	3. Worst Case -> O(log n)
- Space Complexity: O(1) 
- Example:
```
#include <stdio.h>

int main()
{
    int arr[] = {10, 20, 30, 40, 50, 60, 70};
    int n = 7, key = 50;
    int low = 0, high = n - 1, mid;

    while (low <= high)
    {
        mid = (low + high) / 2;

        if (arr[mid] == key)
        {
            printf("Element found at index %d", mid);
            return 0;
        }
        else if (arr[mid] < key)
        {
            low = mid + 1;
        }
        else
        {
            high = mid - 1;
        }
    }

    printf("Element not found");

    return 0;
}
```

---

## Strings INPUT/OUTPUT
- These are functions are used to read and display strings.
- Functions: 
	1. gets(str) -> reads a string until new line is encountered.
	2. puts(str) -> displays a string followed by a new line.
	3. fgets(str, sizeof(str), stdin) -> reads a string with max size including spaces.
	4. fputs(str, stdout) -> writs a string to specified output stream without automatically adding a new line.
- Example:
```
#include <stdio.h>

int main() {
	char str[50];
	printf("Enter a string: ");
	fgets(str, sizeof(str), stdin);

	printf("Output: ");
	puts(str);

	return 0;
}
```
#### Standard String Manipulation Functions
- these are available in `<string.h>`
- Functions:
	1. strlen(str) -> return length of string (excluding `\0`).
	2. strcpy(dest, src) -> copies one string into another.
	3. strcat(dest, src) -> joins (concatenates) two strings.
	4. strcmp(str1, str2) -> compare two strings.
	5. strncpy(dest, src, n) -> copies a specified number of characters.
	6. strncat(dest, src, n) -> appends a specified number of characters.
	7. strncmp(str1, str2, n) -> compare a specified number of character.
	8. strchr(str, ch) -> finds first occurance of a character.
	9. strrchr(str, ch) -> finds the last occurance of a character.
	10. strstr(str, sub) -> finds a substring.
	11. strtok(str, delim) -> splits the string into tokens.

---

## Arrays of Strings
- It is a collection of multiple strings stored in a two dimensional character array.
- Each row represents one string and each column stores a character.
- Syntax: `char str[rows][colums]`
- Example:
```
#include<stdio.h>

int main() {
	char names[3][20] = {"Shubham", "Piko", "Puchku"};
	for(int i = 0, i < 3, i++){
		printf("%s", names[i]);
	}
	return 0;
}
```

---

## Command-Line Arguments
- These are the values passed to a program when it is executed from teh terminal.
- They allow use to provide input without using scanf or other input functions.
- Syntax: `int main(int argc, char*argv[])`
- Parameters: argc -> argument count(numbe fo arguments passed, including program name) ;; argv -> argument vector(array of string containing arguments)

---

## Structures
- It is a user defined data type in C that groups different types of variables under a single name.
- It is used to store related infomation of different data type.
- Syntax: `struct Student {int roll; char name[]; float marks;}`
		  `struct Student s1;`	=> declaration

#### Nested Structs:
- structs declared inside other structs
- used to represent complex data in an organized way.

#### Array of Structures:
- collection of struct variables of same type
- used to store records of multiple entities.

#### Pointer to Structures:
- stores teh address of a structure variable.
- the arrow `->` operator is used to access structure members through point.

---

## Unions
- It is a user defined data type in C that allows different memebers to  share same memory location.
- It is used to store different types of data in same memory space, but only member's value is meaningful at a time.
- Syntax: `union Data {int a; char ch; float f}`
		  `union Data d1;`	=> declaration

---

## Enumerated Types
- Consists of a set of named integer constants.
- It is used to make programs more readable and understandable.
- Syntax: `enum week{MON, TUE, WED}`
		  `enum week day;`	=> declaration
		  `typedef enum week{MON, TUE, WED} day;`
		  `day 1 = MON;`	=> declaration

---

## Bit Fields
- Special structure members that allow specifying the number of bits used to store a vaiable.
- Used to save memory and efficiently mamage individual bits.
- They are declared inside structures or unions.
- They cannot have their adresses taken sing `&`.
- Syntax: `unsigned int a : 2;`

---

## Memory Layout and Alignment
#### Memory Layout
- It refers to how a C program's data is stored and organized in memory.
- A program is geneally divided into following segments:
	1. Text : stores executable instructions :: code.
	2. Data : stores initialized global and static variables.
	3. BSS : stores unintialized global and static variables.
	4. Heap : stores dynamically allocated memory :: malloc and calloc.
	5. Stack : stores local variable, function parameters and function call information.

#### Memory Alignment
- It means placing data at memory adresses that are multiples of a specific number.
- Need: improve CPU memory access efficiency.
		help avoid inefficient memory access.

#### Padding
- It refers to unused bytes inserted by the compiler between structure members or at the end of a structure to satisfy alignment requirements.

---
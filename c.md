1. Data types
    How much memory is used, which type of data is being stored and how operations behave.
    char 1 byte
	short 2 byte
	int 2 or 4 byte
	long 4 byte
	long long 8 byte
	 Data Type- Value Range 
	char 1 byte (8 bits) -128 to 127 (signed) or 0 to 255 (unsigned)
	int 4 bytes (32 bits) -2,147,483,648 to 2,147,483,647 - 2^32 -1 for unsigned.
	Float -4 bytes (32 bits) approx. 3.4E-38 to 3.4E+38 
	Double -8 bytes (64 bits) approx. 1.7E-308 to 1.7E+308
	
	signed int - can store both positive and negative values. unsigned can only store positive values
	
	if negative value is assigned to unsigned int, it wraps around to the maximum possble value of unsigned int which is 2^32 -1. most MCU doesnt have a floating point Unit so they try to avoid float and double as possible as it is expensive too.
	
	type casting is converting from one type to another
	implicit type casting converts smaller data types into larger ones. no data loss and automatic. explicit type casting converts larger data types into smaller types its not safe as data can be lost and it is manual.
	
	Integer overflow
	unsigned char x = 255;
	x = x + 1;
	
	result is 0 as it wraps around.
	
	bitwise AND 
	 to check a bit is set. if both are 1 then 1 else 0
	 
	 bitwise OR
	 to set a bit. if one bit is 1 then 1 else 0.
	 
	 bitwise XOR
	 to toggle a bit. if both bits are same then 0 else 1
	 
	 bitwise NOT
	 it is to clear a bit. it gives the compliment
	 
	
	Bitwise operations allow precise control of hardware registers by setting, clearing, or checking individual bits, which is essential in embedded systems for configuring peripherals and controlling hardware.
	
	x &(x-1) removes the last set bit 
	it checks to find how many ones are there in a binary also we can find the if x is the power of 2
	
	Pointers
	
	pointers allow direct memory access, which is essential in embedded systems for accessing hardware registers and managing efficient data manipulation.
	 Const
	 The value cannot be modified through that variable.
	
	const int *p;      // Cannot change value
	int *const p;      // Cannot change address
	const int *const p;  // Cannot change both
	
	dangling pointer - Pointer pointing to freed memory.
	dynamic memory is avoided in embedded because of fragmentation, unpredictable behaviour.
	
	dereferencing means Access value at the address stored in pointer.
	pointer to pointer
	int x = 10;
	int p = &x;
	int **pp = &p;
	x  → 10
	p  → address of x
	pp → address of p
	A function pointer stores address of a function.
	
	void pointers are generic pointers which cant be accessed directly they have to type casted first
	
	void *ptr;

	int *p = (int*)ptr;

	
	volatile tells the compiler not to optimize a variable because its value may change unexpectedly, such as hardware registers or interrupt variables.
	
	volatile protects correctness
	const protects safety
	
	structures and unions
	it is used to represent hardware registers as they are coupled as groups.
	
	structure pointer
	We use arrow operator:
	UART1->DR
	
	unions
	same like strucutres but they share the same memory used for memory sharing. It is used when different interpretations of the same data are needed. Only one member should be used meaningfully.
	
	
	structure padding
	structure size must be multiple of largest alignment (4 bytes).
	Memory alignment is the practice of placing data at memory addresses that are multiples of their size to ensure efficient and safe access by the processor.
	
	So compiler adds **padding bytes**.
	**struct Test {
    char a;
    int b;
	};
	
	char 1 byte rest 3 bits padding and int the rest 4 bytes. it is used to correct the alignment
	Groups larger types first → less padding. 
	
	storage class
	
	what?
	it has the scope, lifetime, linkage and memory location
	
	1. auto
	   default for local variables.
	   - Scope: inside function
	- Lifetime: created when function starts, destroyed when it ends
	- Memory: Stack
	- Linkage: None
	  
	  2.static
	  static behave differently based on locations
	  2 types
	  
	  static global 
	  Scope: Only inside that file
	Lifetime: Entire program
	Memory: Data/BSS segment
	Linkage: Internal linkage
	This prevents other files from accessing it.
	
	 static local
	 Scope: inside function
	Lifetime: entire program
	Memory: Data segment (not stack)
	Even after function ends, value is preserved.
	
	3. extern
	   Used to declare a global variable defined in another file.
	   - Scope: global
    - Lifetime: entire program
      -  Linkage: external linkage
     - Memory: Data/BSS
       
       4. register
      Suggests compiler to store variable in CPU register instead of RAM
      You cannot take address of register variable:
      
      uninitialized static and global variables are stored in BSS - block started by symbol
      
      global variables 
      initialized outside functions. life cycle entirety in file. stored in DATA/BSS.
      local variable
      stored inside the function,. life cycle just in the function. stored in stack
      heap is used for dynamic allocation, it is done manually ,mallac and free
      
      text section - code
      data- initialized static and global variables
      bss-unnitialized static and global variables
      stack - local variables, function calls and return adresses. grows with recursion. infinite recursion can cause overflow
      heap- dynamic allocation variables, not used in embedded - limited ram, fragmentation and memory loss.
      
      stack overflow can overwrite memory, corrupts data, system crash.
      
      preprocessors
      
      1. define - it is used to create constants and macros
         text like macros
    #define PI 3.14
      Preprocessor replaces PI with 3.14 everywhere.
      its just text substitution instead of real variable and type is not checked
      
      function like macros
      looks like functions
      #define SQUARE(x) ((x)*(x))
      and x =5 then it becomes ((5)**(5))
      
      #ifdef is a conditiional compilation. the rest only is considered if they are defined before
      used to avoid function call overhead - The extra CPU work required to call and return from a function.
      
      Undefined behavior means: Compiler does not define what will happen.
      dereferencing a dangling pointer
      
      If a signed and unsigned integer are compared, and they have the same size, the signed integer is converted to unsigned.
      
      threads
      #include <pthread.h>
		
		void* task(void* arg) {
		    printf("Thread running\n");
		    return NULL;
		}
		
		int main() {
		    pthread_t t;
		    pthread_create(&t, NULL, task, NULL);
		    pthread_join(t, NULL);
		}
		
	If you don’t join:
	Main may exit early
	Thread may not complete
    





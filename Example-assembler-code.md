## Example code

    // Simple routine to flash background colour and create
    // raster line effect.
    start:                    // Label
    mov byte [1025], byte r1  // Set background colour to R1
    inc r1                    // Increase R1
    jmp start                 // Jump back to start.

.

    // Draw "Hello, world!" using system call in text mode.

    mov byte [1024], byte 0   // Set display to text mode.
    pushb 10                  // Push text x position to stack
    pushb 10                  // Push text y position to stack
    pushw hello               // Push word address of message data to stack
    sys 5                     // Syscall 5 draw the text

    mov byte [1025], 5        // Set background colour to green.


    brk                       // Stop execution

    hello: db "Hello, world!",0  // Allocate space for message.


        // Comments can start with // or ;
	//
	mov r1,5      // Move number 5 into register 1
	mov r2,var1   // Move address of var1 into r2
	mov r3,[var2] // Move byte at address var2 into r3

	pua           // Push r1,r2 and r3 on to stack
	call label    // Jump to label (stack contains return location)
	poa           // Pop r1,r2,r3 back from stack
	brk           // Stop execution

		label:            // A label we can jump to
		mov [0xa00], 48  // Put a '0' character to screen text memory
		mov [1025], 14   // Change background colour to light blue
		ret             // return from jump - only use it after a cal


	// Please put data declarations at end of source for now.
	var1: db 0x12  ; Declare a byte containing hex value 0x12
	var2: db 42    ; Declare a byte containing 12

	// END of example program.
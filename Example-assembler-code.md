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
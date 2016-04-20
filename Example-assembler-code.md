## Example code

    // Simple routine to flash background colour and create
    // raster line effect.
    start:                    // Label
    mov byte [1025], byte r1  // Set background colour to R1
    inc r1                    // Increase R1
    jmp start                 // Jump back to start.


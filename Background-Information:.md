An FPGA (Field Programmable Gate Array) is a programmable circuit that programs hardware. These boards contain all sorts of things from clocks, multiplexers, and flip flops. The main purpose we have used these boards is to display certain numbers using the seven-segment display, which looks like a sports arena scoreboard. We have also used these boards to store certain numbers as memory and grabbed them so we could use them multiple times for such things as adding the memory numbers or multiplying them. Another thing the FPGA can do is use different switches or keys and take those numbers as binary numbers and display them on the display. This board comes into play for this project by writing pictures to the monitor and processing the keys to move the character on the screen. 

The type of “code” that we are using is called Verilog. This isn’t a normal coding language like Java, python, or c. Verilog is essentially connecting wires through words. The different ways ECE 287 uses Verilog is through gates and multiplexers to create different ways signals interact with each other.  The gates we use are AND, OR, NOR, NAND, etc. They are used to compare different signals with each other. 


Two digital synchronization pins
Three analog color pins (red, green, blue)


	HSYNC
Tells the screen when to move to a new row of pixels (line has been completed)
Remains in active mode for 640-pixel clock cycles (one row of the VGA display)
Remains high after all 640 cycles through its front porch (16-pixel clock cycles)
Set to logic-level low for 96 cycles (HSYNC pulse)
Set to high through its back porch (48 cycles)
Returns to active mode and the process is repeated for the next row


     VSYNC
Tells the screen when to start a new frame (the screen has been completed)
Remains active for 480 lines
After 480 lines remain high through its back porch (33 lines)
Returns to active mode and the process is repeated for the next frame


	Notes
Pixel clock runs at 25.172mHz
Both HSYNC and VSYNC start in active mode (logic level high)
For each clock cycle the voltages on the RGV lines are varied between 0-0.7V with voltage representing the color intensity for a pixel
After the 640 clock cycles, the RGB lines are set to 0
After 480 lines RGB lines are set to 0

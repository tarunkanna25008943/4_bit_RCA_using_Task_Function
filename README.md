# 4_bit_RCA_using_function
# EXP NP: 4. 4-bit Ripple Carry Adder using Task, and 4-bit Ripple Counter using Function with Testbench
# Aim
To design and simulate a 4-bit-Ripple-counter-using-Function-and-4-bit-Ripple-Adder-using-task using Verilog HDL, and verify its functionality through a testbench in the Vivado 2023.1 environment.

# Apparatus Required
Vivado 2023.1

# Procedure

1. Launch Vivado 2023.1 Open Vivado and create a new project.
2. Design the Verilog Code Write the Verilog code for the seven-segment display, defining the logic that maps a 4-bit binary input to the corresponding segments (a to g) of the display.
3. Create the Testbench Write a testbench to simulate the seven-segment display behavior. The testbench should apply various 4-bit input values and monitor the corresponding output.
4. Create the Verilog Files Create both the design module and the testbench in the Vivado project.
5. Run Simulation Run the behavioral simulation to verify the output.
6. Observe the Waveforms Analyze the output waveforms in the simulation window, and verify that the correct segments light up for each digit.
7. Save and Document Results Capture screenshots of the waveform and save the simulation logs. These will be included in the lab report.

# Verilog Code
# 4 bit Ripple Adder using Task
// 4-bit Ripple Carry Adder using Task 
```
module ripple_adder_task ( input [3:0] A, B, input Cin, output reg [3:0] Sum, output reg Cout ); reg c; integer i;
task full_adder;
    input a, b, cin;
    output s, cout;
    begin
    ///
    end
endtask

always @(*) 
begin
    c = Cin;
    for (i = 0; i < 4; i = i + 1) begin
        full_adder(A[i], B[i], c, Sum[i], c);
    end
    Cout = c;
end
endmodule
```
# Test Bench

```
`timescale 1ns / 1ps

module tb_ripple_carry_adder;

reg [3:0] A, B;
reg Cin;
wire [3:0] Sum;
wire Cout;

ripple_carry_adder uut (
    .A(A),
    .B(B),
    .Cin(Cin),
    .Sum(Sum),
    .Cout(Cout)
);

initial
begin
    A = 4'b0000; B = 4'b0000; Cin = 0;
    #10;

    A = 4'b0101; B = 4'b0011; Cin = 0;
    #10;

    A = 4'b1111; B = 4'b0001; Cin = 0;
    #10;

    A = 4'b1010; B = 4'b0101; Cin = 1;
    #10;

    A = 4'b1111; B = 4'b1111; Cin = 1;
    #10;

    $finish;
end

initial
begin
    $monitor("A=%b B=%b Cin=%b | Sum=%b Cout=%b",
              A, B, Cin, Sum, Cout);
end

endmodule
```

# Output Waveform
<img width="1215" height="712" alt="image" src="https://github.com/user-attachments/assets/5b3c21d4-cdb2-41e1-8f14-a2422a1fe3ec" />


# 4 bit Ripple counter using Function
// 4-bit Ripple Counter using Function 
```
module ripple_counter_func ( input clk, rst, output reg [3:0] Q );
function [3:0] count;
 ///
endfunction

always @(posedge clk or posedge rst) begin
    if (rst)
        Q <= 4'b0000;
    else
        Q <= count(Q);  // use function to increment
end
endmodule
```
# Test Bench

```
`timescale 1ns / 1ps

module tb_ripple_counter;

reg clk, reset;
wire [3:0] count;

ripple_counter uut (
    .clk(clk),
    .reset(reset),
    .count(count)
);

// Clock generation
always #5 clk = ~clk;

initial
begin
    clk = 0;
    reset = 1;

    #10 reset = 0;

    // Allow counter to run
    #320;

    $finish;
end

initial
begin
    $monitor("Time=%0t | Reset=%b | Count=%b (%d)",
              $time, reset, count, count);
end

endmodule
```

# Output Waveform
<img width="1262" height="712" alt="image" src="https://github.com/user-attachments/assets/cd84e07d-6f68-4a14-9920-e8842aad951c" />

# Conclusion
In this experiment, a 4-bit-Ripple-counter-using-Function-and-4-bit-Ripple-Adder-using-task was successfully designed and simulated using Verilog HDL.

# Conclusion
In this experiment, a 4-bit-Ripple-counter-using-Function-and-4-bit-Ripple-Adder-using-task was successfully designed and simulated using Verilog HDL.

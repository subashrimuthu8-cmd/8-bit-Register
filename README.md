## EXPT NO:1	DESIGN AN 8-BIT REGISTER USING VERILOG
## REG NO : 212226370006
## NAME : SUBASHRI M

## Aim:
To design and simulate an 8-bit Register using JK flip-flops in structural
Verilog, and verify its functionality through simulation in Xilinx Vivado.

## Requirement:
1.	System Verilog-supported software (ModelSim or Xilinx Vivado)
2.	Computer system with a supported operating system (Windows/Linux/Mac)

## Verilog Code:
```
module reg8_sync_load (
    input wire    clk,     
    input wire    rst,     
    input wire   load,    
    input wire [7:0] d,       
    output reg [7:0] q        
);
always @(posedge clk) begin
    if (rst)
        q <= 8'b00000000;     
    else if (load)
        q <= d;               
end
endmodule
```
## Testbench code(tb_reg8_sync_load):
```
`timescale 1ns/1ps
module tb_reg8_sync_load;
reg clk;
reg rst;
reg load;
reg [7:0] d;
wire [7:0] q;
reg8_sync_load uut (
    .clk(clk),
    .rst(rst),
    .load(load),
    .d(d),
    .q(q)
);
always #5 clk = ~clk;
initial begin
    clk = 0;
    rst = 1;
    load = 0;
    d = 8'h00;
    #10 rst = 0;
    d = 8'hA5; load = 1;
    #10 load = 0;      
    d = 8'h3C; load = 1;
    #10 load = 0;
    d = 8'hFF; load = 0;
    #20;
    rst = 1; #10;
    rst = 0;
#20 $stop;
end
endmodule
```
## Procedure:
1.	Understand the Design Requirements:
  a.	An 8-bit register stores an 8-bit input value on the rising edge of the clock.
  b.	The register can be reset asynchronously to clear its contents (set to 00000000).
  c.	A load signal is used to control when new data is written to the register.
2.	Define the Inputs and Outputs:
  a.	Inputs:
     i.	clk – Clock signal (rising edge triggered).
     ii.	rst – Asynchronous reset signal (active high).
     iii.	load – Load signal to control data transfer.
      iv.	d[7:0] – 8-bit data input.
  b.	Outputs:
       i.	q[7:0] – 8-bit output that stores the data.
3.	Write the Verilog HDL Code:
  a.	Implement the register using always blocks sensitive to the clock and reset signals.
  b.	Use non-blocking assignments (<=) to ensure synchronous behavior.
4.	Develop the Testbench:
  a.	Create a testbench to simulate and verify the behavior of the 8-bit register.
  b.	Apply test cases with different combinations of clk, rst, load, and d to ensure proper operation. 
5.	Simulation in Xilinx Vivado:
  a.	Step 1: Create a New Project in Vivado:
  b.	Open Xilinx Vivado and create a new project.
  c.	Select RTL Project and name it (e.g., Register_Project).
  d.	Skip adding constraints if you are focusing on simulation only.
  e.	Step 2: Add Design and Testbench Files:
  f.	Add register8.v as the design source.
  g.	Add tb_register8.v as the simulation source.
  h.	Step 3: Synthesize the Design:
  i.	Run Synthesis to ensure the Verilog code has no syntax errors.
  j.	Step 4: Simulate the Design:
  k.	In the Flow Navigator, click Run Simulation > Run Behavioral Simulation.
  l.	Add all signals to the waveform.
  m.	Observe the transitions of q based on clk, rst, and load signals.

6.	Verify the Simulation:
  a.	Check the Waveform:
     i.	When rst is asserted (high), q should reset to 00000000.
    ii.	When load is high, d should transfer to q on the next rising edge of clk.
   iii.	If load is low, q retains its previous value.

7.	Export the Waveform (Optional):
  a.	In the waveform window, export the waveform as a .png or .pdf by selecting

## Output:
<img width="1050" height="592" alt="image" src="https://github.com/user-attachments/assets/b8e678bd-9001-4279-a647-1d996643f0bb" />

## Conclusion:
•	An 8-bit register was successfully designed and simulated using Verilog HDL.
•	The simulation verified that the register loads data correctly when the load signal is high and resets to zero when rst is asserted.
•	The design is simple and modular, making it easy to expand to 16-bit or 32-bit registers.













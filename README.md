# EXPT 2 - Verification of Logic Gates
### SIMULATION AND VERIFICATION OF AND,OR,NOT,NAND, NOR, XOR GATES
## Aim
To design, implement, and verify the functionality of basic AND,OR,NOT,NAND, NOR, and XOR logic gates using Verilog HDL, and verify the functionality using Synopsys VCS and DVE.
# Software Required
•	Synopsys VCS
•	Synopsys DVE
•	Linux Terminal
•	Verilog HDL
# Boolean Function
The basic logic gates realize the following Boolean functions:
• AND: y_and  = a & b;
• OR: y_or   = a | b;
• NOT: assign y_not  = ~a;
•	NAND: Y_NAND = ~(a & b)
•	NOR: Y_NOR = ~(a | b)
•	XOR: Y_XOR = a ^ b

# Theory / Synopsis
Logic gates are the basic building blocks of digital systems. NAND and NOR are universal gates. XOR produces 1 when its inputs differ, while XNOR produces 1 when its inputs are equal.
# Files to be Created
File name	Purpose
logic_gates.v	Logic-gate RTL
logic_gates_tb.v	All input combinations and VCD generation
 # Verilog  Program
 ```
module logic_gates (
    input  wire a,
    input  wire b,
    output wire y_and,
    output wire y_or,
    output wire y_not,
    output wire y_nand,
    output wire y_nor,
    output wire y_xor
);
    assign y_and  = a & b;
    assign y_or   = a | b;
    assign y_not  = ~a;
    assign y_nand = ~(a & b);
    assign y_nor  = ~(a | b);
    assign y_xor  = a ^ b;
endmodule
 ```

# **Test Bench Program**
```
module logic_gates_tb;
    reg a, b;
    wire y_and, y_or, y_not, y_nand, y_nor, y_xor;

    logic_gates uut (
        .a(a), .b(b),
        .y_and(y_and), .y_or(y_or), .y_not(y_not),
        .y_nand(y_nand), .y_nor(y_nor), .y_xor(y_xor)
    );

    initial begin
        $monitor("a=%b b=%b | AND=%b OR=%b NOT(a)=%b NAND=%b NOR=%b XOR=%b",
                  a, b, y_and, y_or, y_not, y_nand, y_nor, y_xor);
        a=0; b=0; #10;
        a=0; b=1; #10;
        a=1; b=0; #10;
        a=1; b=1; #10;
        $finish;
    end
endmodule

```
 
<img width="950" height="491" alt="truth_table_logic_gates" src="https://github.com/user-attachments/assets/a3512ad4-c528-484e-a5f5-399b5dfa333e" />



# Simulation Procedure
STEP 1 – Open Terminal
Open a terminal in the experiment folder.
bash

STEP 2 – Load Synopsys Environment
source /synopsys/start.sh

STEP 3 – Compile Using VCS
vcs logic_gates.v logic_gates_tb.v -full64
If compilation is successful, VCS generates the simulation executable:
simv

STEP 4 – Run Simulation
./simv
The terminal displays the input combinations and corresponding output F.
A VCD waveform file is also generated:
exp1_boolean_min.vcd

STEP 5 – Open DVE
dve -full64
Other option
dve -full64 &
A DVE environment will open.

DVE Waveform Verification
In DVE:
Open the testbench hierarchy.
Locate the signals: 
a
b
y_AND
y_OR
y_NOT
y_NAND
y_NOR
y_XOR
Add the signals to the waveform window.
Run/inspect the waveform.
Verify that y_nand = 1 only when a=1 AND b=1 — the single combination where both inputs are high.
Verify that y_nor = 1 whenever a=1 OR b=1 (any input high forces the output high).
Verify that y_xor is always the exact complement of a, regardless of b.
The waveform should agree with the truth table.
# Expected Result
The basic logic gates — AND, OR, and NOT — were realized using Verilog HDL:
y_AND = a & b
y_OR = a | b 
y_NOT= ~a
Y_NAND =  ~(a & b)
Y_NOR = ~(a | b)
Y_XOR =  a ^ b
The design was compiled and simulated using Synopsys VCS, and the functionality was verified using DVE waveform analysis, matching the expected truth table.
Output
<img width="1916" height="255" alt="Screenshot 2026-12-01 165138" src="https://github.com/user-attachments/assets/ef231a91-0f64-4cf5-88dd-a12db2310571" />







# OUTPUT
<img width="1638" height="869" alt="dlcd 2 edited" src="https://github.com/user-attachments/assets/feb07b18-2ed8-4295-bb14-d4c612808c18" />



 

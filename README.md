AIM:

To design a Full Adder  circuit and verify its truth table in Quartus using Verilog programming.

Equipments Required:

Hardware – PCs, Cyclone II , USB flasher

Software – Quartus prime

Full Adder 

Full adder is a digital circuit used to calculate the sum of three binary bits. It consists of three inputs and two outputs. Two of the input variables, denoted by A and B, represent the two significant bits to
be added. The third input, Cin, represents the carry from the previous lower significant position. Two outputs are necessary because the arithmetic sum of three binary digits ranges in value from 0 to 3, and
binary 2 or 3 needs two digits. The two outputs are sum and carry.

Sum =A’B’Cin + A’BCin’ + ABCin + AB’Cin’ = A ⊕ B ⊕ Cin

Carry = AB + ACin + BCin
 
Figure -1 FULL ADDER

Truthtable

Procedure


1.A full adder adds three input bits: A, B, and Cin.

2.It gives two outputs: Sum and Carry-out.

3.First, make a truth table for all combinations of A, B, and Cin.

4.From the truth table, write the formulas:

  Sum = A XOR B XOR Cin

   Carry = AB + ACin + BCin

5.Draw the circuit using two half adders and one OR gate.

6.Finally, check the outputs with the truth table to verify the circuit.

Program:

/* Program to design a full adder  circuit and verify its truth table in quartus using Verilog programming.

Developed by:JAYACHANDRA V
RegisterNumber:25017587 */

RTL Schematic

Output Timing Waveform

Result: 

Thus, the Full Adder  circuits are designed and the truth tables is verified using Quartus software.

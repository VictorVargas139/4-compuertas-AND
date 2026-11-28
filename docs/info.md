<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Four 2 - input AND gates are chained to model a safe machine start .
Y0 = A AND B ( system enabled ) , Y1 = Y0 AND C ( motor ready ) ,
Y2 = Y1 AND D ( start ) and Y3 = C AND D ( two - hand control ) .
The circuit is purely combinational .

## How to test

Set the inputs A to D through all 16 combinations and compare
the outputs Y0 to Y3 with the truth table of the design 

## External hardware

A 74 LS08 quad 2 - input AND integrated circuit , a breadboard ,
switches and LEDs with current - limiting resistors .

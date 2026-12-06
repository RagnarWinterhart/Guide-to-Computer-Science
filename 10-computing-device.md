# Computing Devices

## Boolean Logic
Simple boolean functions include: 'not', 'and', and 'or' functions.

There's also 'NOR' (NOT OR), 'NAND' (NOT AND), and xy' (AND NOT)

As well as majority 'MAJ' and odd-parity 'ODD' these are functions of three or more variables. 'MAJ' is 1 if more arguments are 1 than 0 other wise its 0. 'ODD' 1 if an odd number of arguments is 1, 0 otherwise. 

Truth tables are an organized way to specify a boolean functions value for each possible value of its arguments.

## Circuit Model

A circuit is a network of wires, power, and control switches that transforms values on input wires into output values on output wires.

Wires connect to eachother, to a power source and to controlled switches. A controlled switch is where two wires cross and one of them terminates just after the cross. In a diagram wires are represented as lines.

Dots are used to represent connection to an input anywhere in a circuit. 

Any wire connected to a wire with a value of 1 also has a value of 1. Controlled switches can break these connections and make a wire connected to a wire with a value of 1 have a value of 0. 

Generally controlled switches can be though of as having an input value. It is like a straight line where the input and output line up and the control crosses at that point of intersection. So if the switch control line is 0 then the input and output wires are connected and both have the same values. If the switch control line is 1 then the input and output lines are not connected and so have different values. 


Combinational circuits havbe no loops and as consequence and so ouput values depend only on the input values and not on order they are presented.

Sequential circuits may have loops and so many such circuit's output values do depend on the sequence of the inputs. 

A gate is a circuit that implements a boolean function
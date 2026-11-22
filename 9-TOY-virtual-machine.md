# TOY Virtual Machines 
TOY Virtual Machines are simplified software-based computers designed for the purpose of demonstating how real computers or processors work. They provide small controll environments where programs can be executed using only a limited set of instructions rather than relying on a computer's physical hardware.

### Componets:
- Memory
- Registers
- Instruction Set
- Program Counter
- Instruction Decoder
- Execution Engine

### How They Work: 

 1. Fetch: Retrives the next instruction from meory
 2. Decode: Interpret the instruction and determine what operation the instruction represents
 3. Execute: Perfrom the instructed operation
 4. Repeat: Loop this process until the program ends


 ### Why are they useful? 

 They allow us to see how CPUs execute instructiosn.

 How memory and registers interact. 

 How assembly and instruction sets work.

How programs can be represented at a low level.

And finally how interpreters and compilers operate. 

### The JVM, Java Virtual Machine
The JVM is a defined virtual machine with many characteristics of a real machine, but with an instruction set called bytecode. It acts as an intermediary between Java programs and the computers hardware. First Java code is compiled into bytecode, which the JVM then interprets or compiles into machine specific instructions. This allows for Java to be run on various different OSs and hardware without needing specific recompiles for each platform.
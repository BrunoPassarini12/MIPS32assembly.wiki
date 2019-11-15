The MIPS language is what is called a RISC assembly language. That means Reduced Instruction Set Computer. It’s a language suited for simple machines, or if you want to design a machine to a very specific task, even if complex, for it has a reduced set of instructions implemented on hardware. One example, aside MIPS, would be the Microchip Assembly Language, with no more than 40 instructions on the most robust of their controllers, and all of them implemented on the hardware.

Now, the x86 and other assembly languages used by PC manufacturers are what are called Complex Instruction Set Computer (CISC). These instructions sets have hundreds of instructions. And a special characteristic of those languages is that not all of the instructions are implemented on hardware. They have a special layer of software , the microcode, that is responsible to convert a complex instruction, that is a instruction that is part of their set that isn’t implemented on hardware, in instructions that are implemented physically to return the expected result.

Now, as you may have noticed if you used the MARS to simulate a MIPS machine, it does something like that when you use the load instruction. And that serves just to show that some assembly languages may have characteristics of both types.

Later today I will post a longer text, with references, talking about the hardware and it’s relation to the assembly language.

I hope it helps.
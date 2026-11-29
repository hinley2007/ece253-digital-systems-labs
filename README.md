# ECE253 Digital and Computer Systems: lab write-ups

Write-ups of the labs I completed on my own in ECE253 (Digital and Computer Systems), a second-year Engineering Science course at the University of Toronto, in Fall 2026. The labs start with discrete logic chips on a breadboard and end with bare-metal RISC-V assembly driving peripherals on an FPGA board.

> **Why there is no source code here.** These are graded course labs, so I keep my solutions private in line with U of T's academic integrity expectations. I'm glad to walk through any of the designs in an interview.

## At a glance

| Lab | Topic | What I built | Where it ran |
|---|---|---|---|
| 1 | 7400-series logic | 2-to-1 multiplexer and a four-variable logic function from NOT, AND and OR chips | Breadboard |
| 2 | Hierarchy and multiplexers | 7400-series chip models, structural 2-to-1 mux, 7-to-1 mux | ModelSim |
| 3 | Adders and ALUs | 4-bit ripple-carry adder; combinational ALU; registered ALU | ModelSim, DE1-SoC |
| 4 | Clocks and counters | Rotating shift register; parameterized rate divider and hex counter | ModelSim, DE1-SoC |
| 5 | Finite state machines | Sequence detector; 16-bit multicycle processor; restoring divider | ModelSim, DE1-SoC |
| 6 | RISC-V assembly basics | Sum and count of a list in memory | CPUlator, DE1-SoC |
| 7 | Subroutines | Longest run of 1s across a list; in-place bubble sort | CPUlator |
| 8 | Memory-mapped I/O and timers | Pushbutton-controlled LED display; pausable counters timed by a delay loop and by a hardware timer | CPUlator, DE1-SoC |

## Tools

- **HDL and simulation:** SystemVerilog, ModelSim (Intel FPGA Edition)
- **FPGA:** Terasic DE1-SoC (Intel Cyclone V), Quartus Prime
- **Processor and assembly:** RISC-V (RV32I) assembly on the Nios V soft processor, CPUlator, Intel FPGA Monitor Program
- **Bench:** 7400-series TTL chips on a breadboard

## Lab 1: Building circuits with 7400-series chips

Two combinational circuits, a 2-to-1 multiplexer and a four-variable logic function, built using only 74LS04 (NOT), 74LS08 (AND) and 74LS32 (OR) chips. For each one I derived the truth table, drew a schematic with chip and pin numbers, wired it on a breadboard and demonstrated it to a TA.

This lab is what makes the later HDL work concrete: every SystemVerilog module after it describes gates and wires like these.

## Lab 2: Hierarchy, multiplexers and case statements

My first SystemVerilog.

- **7400-series chip models.** Modules for the 74LS04 hex inverter, 74LS08 quad AND and 74LS32 quad OR, with ports named after the real pin numbers.
- **Structural 2-to-1 multiplexer.** One instance of each chip model, wired together with named port connections. It is the HDL version of the Lab 1 breadboard circuit, with the unused gates left unconnected.
- **7-to-1 multiplexer.** A behavioural version using `always_comb` and a `case` statement, with a default branch so the unused eighth select code doesn't infer a latch.

Verified in ModelSim. Both parts pass the course's automated tester (6 of 6 checks).

## Lab 3: Ripple-carry adder and ALUs

- **4-bit ripple-carry adder.** A full-adder module built from propagate and generate terms, instantiated four times with each carry-out wired to the next stage's carry-in. The adder outputs all four carries, not only the final one.
- **Combinational ALU.** Two 4-bit inputs, a 2-bit function select and an 8-bit output. It adds using my ripple-carry adder as a submodule, reports whether any bit of the two inputs is set (one reduction OR over the concatenated inputs), reports whether all bits are set (one reduction AND), or concatenates the inputs. Each result is computed on its own wire and a `case` statement acts as the output multiplexer.
- **Registered ALU.** An ALU whose result is stored in an 8-bit register with a synchronous reset, with the register's low four bits fed back as one operand. On each clock edge it adds or multiplies the input and the fed-back value, shifts the fed-back value left by the input amount, or holds. Unused function codes also hold, so the register never takes an unintended value.

Verified in ModelSim, then ran both ALUs on the DE1-SoC board.

## Lab 4: Clocks and counters

- **4-bit rotating register with parallel load.** Four instances of a one-bit cell (a D flip-flop with synchronous reset, fed by two 2-to-1 multiplexers) connected in a ring. Control inputs select parallel load, rotate left, rotate right, or arithmetic shift right, where the sign bit is replicated instead of wrapping around.
- **Hex counter with selectable speed.** A 0-to-F counter that advances on every clock, or at 1 Hz, 0.5 Hz or 0.25 Hz, depending on a 2-bit speed input.
  - A rate divider counts down from a reload value and raises a one-clock enable pulse at zero. A second counter increments only on that pulse, so the whole design stays in one clock domain instead of using a divided clock.
  - The clock frequency is a module parameter and the divider width is computed with `$clog2`. The same code is an 11-bit divider at the 500 Hz clock used in simulation and a 28-bit divider at the board's 50 MHz.
  - A speed change takes effect only when the current countdown finishes, which keeps the pulse spacing clean.

Verified in ModelSim (course tester: 5 of 5 checks), then run on the DE1-SoC from its 50 MHz clock with the count on a seven-segment display.

## Lab 5: Finite state machines

- **Sequence detector.** A seven-state Moore machine that raises its output when the last four input bits were 1111 or 1101, with overlapping matches allowed. It is written in the three-block style: a combinational next-state `case`, a clocked state register with synchronous reset, and separate output logic, with the states declared as an `enum`. I started from the course template and filled in the state transitions and reset. Run on the DE1-SoC with the input on a switch, the clock on a pushbutton and the state on the LEDs.
- **16-bit multicycle processor.** A small processor with two general-purpose registers that executes `mv`, `add`, `sub` and `mult`, each taking either a register or a 12-bit sign-extended immediate as its source operand.
  - *Datapath:* registers R0 and R1, an operand register, a result register, an instruction register, a four-way multiplexer acting as the internal bus, and an ALU.
  - *Control:* a four-state FSM that decodes the instruction and sequences the register enables, bus select and ALU operation. A move finishes in two clock cycles and arithmetic in four (fetch, load operand, compute, write back).
  - The course supplied the module skeleton, the block diagram and the control-signal table. I completed the control FSM and wrote the datapath logic.
  - Verified in ModelSim, including the course tester's 20 control-path and datapath checks.
- **4-bit restoring divider (optional bonus).** Designed from the algorithm description, with my own datapath, state diagram and code.
  - *Datapath:* a divisor register, a dividend register that becomes the quotient as it shifts, and a 5-bit partial-remainder register. The extra bit shows when a trial subtraction went negative and has to be restored.
  - *Control:* a six-state FSM (idle, four iteration states, done). Inputs are registered in one cycle and the result is ready exactly four cycles later, one per dividend bit. It is then held with a valid flag until the next start.
  - Verified in ModelSim (course tester: 6 of 6 checks).

## Lab 6: Introduction to RISC-V assembly

My first assembly program for the Nios V (RISC-V) processor in the DE1-SoC Computer system. It walks a list in memory that ends with -1 and leaves the sum in one register and the element count in another. I developed it in CPUlator, then loaded it onto the DE1-SoC with the Monitor Program and showed the sum on the LEDs.

## Lab 7: Subroutines in RISC-V assembly

- **Longest run of 1s across a list.** I turned a provided bit-counting loop (AND the word with itself shifted right by one until it reaches zero, counting the iterations) into a `ONES` subroutine that follows the RISC-V calling convention: argument and return value in `a0`, and only caller-saved temporaries used inside. The main loop calls it for each word of a list that ends with -1 and keeps the maximum.
- **In-place bubble sort.** Sorts a list of unsigned 32-bit words whose first entry is its length. A `SWAP` subroutine takes the address of an element, compares it with its neighbour using an unsigned comparison, swaps the two in memory if they are out of order and returns whether it swapped. The main routine shortens each pass by one and stops early when a pass makes no swaps.

Developed and debugged in CPUlator.

## Lab 8: Memory-mapped I/O, polling and timers

Bare-metal programs that talk to the DE1-SoC's peripherals directly through their memory-mapped registers.

- **Pushbutton-controlled display.** Polls the pushbutton data register and writes a value to the LED register. One key sets it to 1, one increments (stopping at 15), one decrements (stopping at 1) and one blanks the display. The program waits for the key to be released, so one press is one action.
- **Counter with a software delay.** An 8-bit counter on the LEDs that advances about every 0.25 s using a delay loop, and pauses or resumes on any key press. Presses are read from the edge-capture register so a short tap during the delay isn't missed. The delay is split into 100 short chunks with a check between them, so the counter reacts to a press within a few milliseconds.
- **Counter with a hardware timer.** The same counter, timed by the board's 100 MHz interval timer. The period of 25,000,000 clocks per quarter second is written across the timer's two 16-bit period registers, the timer runs in continuous mode, and the main loop polls its timeout flag alongside the key edge-capture register. Pausing stops the timer and resuming starts a fresh interval. Demonstrated on the DE1-SoC board.

## What these labs exercised

- RTL design in SystemVerilog: combinational and sequential blocks, enumerated-state FSMs, parameterized modules, structural hierarchy
- Splitting a design into a control path and a datapath
- Simulating in ModelSim before bringing a design up on the FPGA in Quartus
- Clock enables and synchronous resets in a single clock domain
- The assembly-level view of a processor: calling convention, memory-mapped I/O, polling, edge capture and hardware timers

## Contact

Henley He, Engineering Science, University of Toronto. [LinkedIn](https://www.linkedin.com/in/zhangtian-henley-he)

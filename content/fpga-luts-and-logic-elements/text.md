You have already used an FPGA in lab. You write Verilog, click the button to program the board, and a few seconds later your circuit is running. This topic looks at what that button actually changes inside the chip. The answer starts with a part you already know, the multiplexer, and ends with a complete state machine built from three small, identical blocks.

## Fixed Function versus Programmable

Most chips are fixed. A circuit that computes $Y = AB + C$ can be built from an AND gate and an OR gate, and once those gates are wired together in metal at the factory, the chip computes $AB + C$ for the rest of its life.

An FPGA (field-programmable gate array) starts from the other end. It is a grid, often called the **fabric**, of identical blocks called **logic elements**, with channels of wire running between them and a programmable switch wherever wires meet. When the chip comes out of the box, nothing is connected. What turns it into a circuit is a large set of memory cells called **configuration bits**: they decide what each logic element computes and which wires connect to which. The file you load onto your board in lab, the bitstream, is exactly that set of bits.

Load one bit pattern, and some logic elements go to work and some wires connect to form Design A. Load a different pattern, and the same chip is Design B. Nothing physical changed; only the bits did. The rest of this topic is about what is inside one logic element that lets a single block become any piece of logic.

## A Multiplexer Is a Truth Table

A 4:1 multiplexer has four data inputs, numbered 0 to 3, and two select inputs. The select inputs form a binary number, and the mux passes the data input with that number to its output. In <b data-topic="multiplexers">Multiplexers</b> this was a way to route signals. It is also a way to compute any function of the select inputs.

Connect the select inputs to $A$ and $B$, with $A$ as the more significant bit, so the select value is the row number of a two-input truth table. Then put a constant on each data input: the function's output for that row. Whatever $A$ and $B$ are, the mux passes along that row's entry, so the mux output *is* the function.

| $A$ | $B$ | Row (select) | AND | OR | XOR | NAND |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 | 1 | 1 | 1 |
| 1 | 0 | 2 | 0 | 1 | 1 | 1 |
| 1 | 1 | 3 | 1 | 1 | 0 | 0 |

To make an AND gate, put 0, 0, 0, 1 on data inputs 0 through 3. Select 00 passes a 0; select 11 passes the 1. To make an XOR gate instead, use 0, 1, 1, 0. Every one of the sixteen possible functions of two inputs is just a different set of four constants on the same mux.

## Mux Plus Memory: The Lookup Table

If those four constants are wired in, we are back to a fixed chip. The fix is to store them in memory. Put four memory cells on the data inputs, and the function is whatever is stored in them. Rewrite one cell and the function changes, with no change to any wire.

This structure is a **lookup table**, or **LUT**: the inputs form an address, and the output is the bit stored at that address. A two-input LUT holds four bits, which is not very practical, so FPGAs use larger ones. A four-input LUT has sixteen memory cells and a 16:1 mux; its inputs $I_3 I_2 I_1 I_0$ form a four-bit address that picks one of the sixteen rows. The sixteen stored bits are the truth table of the LUT's function, and the cells are configuration bits, written when the FPGA is programmed.

## Counting What a LUT Can Do

A LUT with $k$ inputs has $2^k$ rows, so it needs $2^k$ bits of memory. Each pattern of those bits is a different function, and $2^k$ bits can be set in $2^{2^k}$ ways, so a $k$-input LUT can be any one of $2^{2^k}$ functions.

| Inputs $k$ | Memory bits $2^k$ | Functions possible $2^{2^k}$ |
|:-:|:-:|:-:|
| 2 | 4 | 16 |
| 3 | 8 | 256 |
| 4 | 16 | 65,536 |
| 5 | 32 | 4,294,967,296 |
| 6 | 64 | about $1.8 \times 10^{19}$ |

The numbers grow very fast. Many current FPGAs use six-input LUTs with 64 bits each.

This changes how the cost of a circuit is counted. Built from gates, an AND of four inputs is one gate, the XOR of four inputs (parity) takes three two-input XOR gates, and "at least three of the four inputs are 1" takes four three-input AND gates and an OR gate, five gates in all. In an FPGA, each of those is exactly one four-input LUT: the same sixteen bits with different contents. As long as a function fits in the LUT's inputs, you fill in its truth table and the number of gates it would have needed does not matter. **Cost is counted in inputs, not gates.** A function of five inputs needs more than one four-input LUT; two LUTs and a 2:1 mux will do it.

## The Logic Element

A LUT alone is combinational: its output follows its inputs. Sequential circuits also need storage, so each LUT in an FPGA is paired with a D flip-flop. The flip-flop copies the LUT's output on each rising clock edge and holds it until the next one.

An output mux then chooses between the two paths: straight from the LUT, or through the flip-flop. The mux is set by one more configuration bit. With the bit at 0, the logic element is combinational logic. With the bit at 1, it is combinational logic feeding a flip-flop, which is exactly the structure used to build the state memory of a state machine. The LUT, the flip-flop and the output mux together make one **logic element**, the block repeated in every tile of the fabric. (Vendors give it other names: logic cell, slice, adaptive logic module.)

## From Verilog to a Logic Element

This is where the Verilog you write ends up. The two kinds of assignment map onto the two settings of the output mux:

```verilog
module le_demo (
  input      clk,
  input      a, b, c, d,
  output     y,
  output reg q
);
  assign y = (a & b) | (c & d);      // LUT only: mux bit 0

  always @(posedge clk)
    q <= (a & b) | (c & d);          // LUT + flip-flop: mux bit 1
endmodule
```

Both lines compute the same four-input function, so both use one LUT holding the same sixteen bits, `0001000100011111` for addresses $abcd = 0000$ through $1111$. The `assign` is combinational: the synthesis tool sets the logic element's mux bit to 0, and $y$ changes as soon as an input changes. The `always @(posedge clk)` block is registered: the mux bit is 1, and $q$ changes only on a rising clock edge. Simulating the module in Icarus Verilog, with $q$ starting at 0, shows the difference:

```text
t=1  a b c d = 0 0 0 0   y=0 q=0
t=2  a b c d = 1 1 0 0   y=1 q=0
t=3  rising edge          y=1 q=1
```

When $a$ and $b$ become 1, $y$ follows at once, while $q$ waits for the clock edge.

## A Full Adder in Two LUTs

The full adder has three inputs, $a$, $b$ and $c_{\mathit{in}}$, and two outputs, $\mathit{sum}$ and $c_{\mathit{out}}$. Earlier in the course it was built from its truth table by writing an equation for each output and drawing the gates. In an FPGA, most of those steps disappear.

Each output is its own function of three inputs, so each gets its own four-input LUT. Only three inputs are needed, so the fourth input, $I_3$, is tied to 0 and the inputs $I_2 I_1 I_0$ are $a$, $b$, $c_{\mathit{in}}$. Copy the $\mathit{sum}$ column of the truth table into the first LUT and the $c_{\mathit{out}}$ column into the second:

| Address $0\,a\,b\,c_{\mathit{in}}$ | $\mathit{sum}$ (LUT 1) | $c_{\mathit{out}}$ (LUT 2) |
|:-:|:-:|:-:|
| 0000 | 0 | 0 |
| 0001 | 1 | 0 |
| 0010 | 1 | 0 |
| 0011 | 0 | 1 |
| 0100 | 1 | 0 |
| 0101 | 0 | 1 |
| 0110 | 0 | 1 |
| 0111 | 1 | 1 |
| 1000–1111 | never read | never read |

Rows 1000 through 1111 are never addressed, because $I_3$ is always 0. Both logic elements use the combinational path, mux bit 0. For any row, both LUTs read the same address and produce that row's sum and carry. No gates were designed; the truth table went straight into memory, and that copying is what a synthesis tool does for you.

## A State Machine in Three Logic Elements

The last example is a complete finite state machine, a Moore machine like those in <b data-topic="sequence-detector">Sequence Detector</b>, that raises $z$ when it has seen the input sequence 1 1 0. It has four states, encoded in two state bits $q_1 q_0$:

| State | $q_1 q_0$ | Meaning | $z$ |
|:-:|:-:|---|:-:|
| S0 | 00 | nothing useful seen | 0 |
| S1 | 01 | seen 1 | 0 |
| S2 | 10 | seen 1 1 | 0 |
| S3 | 11 | seen 1 1 0 | 1 |

From S0 a 1 goes to S1 and a 0 stays. From S1 a 1 goes to S2 and a 0 returns to S0. From S2 a 0 goes to S3 and a 1 stays in S2. From S3 a 1 goes to S1, since that 1 could start a new 1 1 0, and a 0 returns to S0.

Before FPGAs, the next step would be Karnaugh maps for each D input. Here those maps are unnecessary: each next-state bit is just a function of $q_1$, $q_0$ and $x$, and a function of three inputs fits in one LUT. Each state bit gets a logic element with its mux bit at 1, so its flip-flop holds the bit, and its LUT holds that bit's column of the next-state table. The output $z$ depends only on the state, so it needs no storage: it is a third LUT with its mux bit at 0. All three LUTs are addressed by $q_1 q_0 x$, with $I_3$ tied to 0:

| $q_1\,q_0\,x$ | Next $q_1$ | Next $q_0$ | $z$ |
|:-:|:-:|:-:|:-:|
| 000 | 0 | 0 | 0 |
| 001 | 0 | 1 | 0 |
| 010 | 0 | 0 | 0 |
| 011 | 1 | 0 | 0 |
| 100 | 1 | 1 | 0 |
| 101 | 1 | 0 | 0 |
| 110 | 0 | 0 | 1 |
| 111 | 0 | 1 | 1 |

The $z$ column comes in pairs because $x$ does not affect a Moore output. On each clock, every LUT reads the row for the current state and input, and the two flip-flops take the next state. Starting in S0 and clocking in 1 1 0 1 1 0 0, the machine moves through S1, S2, S3, S1, S2, S3, S0, and $z$ is 1 after the third and sixth clocks.

Three LUTs, two flip-flops and three mux bits are the whole machine. When you synthesize a state machine for the FPGA on your lab board, this is what your Verilog becomes.

## Key Takeaways

- An FPGA is a fabric of identical logic elements and programmable wiring; configuration bits, loaded after manufacture, decide what it does.
- A multiplexer with constants on its data inputs computes any function of its select inputs, because the select value is the truth table's row number.
- Replacing the constants with memory cells makes a lookup table: a $k$-input LUT holds $2^k$ bits and can be any of $2^{2^k}$ functions.
- In an FPGA, cost is counted in inputs, not gates: any function that fits in a LUT's inputs costs one LUT.
- A logic element is a LUT, a D flip-flop and an output mux; one configuration bit chooses combinational (`assign`, mux bit 0) or registered (`always @(posedge clk)`, mux bit 1).
- A full adder is two LUTs, and a four-state FSM is three logic elements: two registered for the state bits and one combinational for the output.

## Review Questions

**1. A 4:1 mux has select inputs $A B$ (with $A$ the more significant bit) and constants 1, 0, 0, 1 on data inputs 0 through 3. What function does it compute?**

A) AND\
B) XOR\
C) XNOR\
D) NOR

**2. How many configuration bits does a 5-input LUT hold?**

A) 5\
B) 10\
C) 32\
D) 4,294,967,296

**3. Which of these needs the most four-input LUTs?**

A) The AND of four inputs\
B) The parity (XOR) of four inputs\
C) "At least three of four inputs are 1"\
D) The AND of five inputs

**4. In a logic element, what does the output mux's configuration bit select?**

A) Which of the LUT's memory rows is read\
B) Whether the output comes straight from the LUT or from the flip-flop\
C) Which clock edge the flip-flop uses\
D) Whether the LUT has four or six inputs

**5. A designer writes `always @(posedge clk) q <= a ^ b;`. How does synthesis set the logic element?**

A) LUT holds XOR, mux bit 0\
B) LUT holds XOR, mux bit 1\
C) No LUT, flip-flop only\
D) Two LUTs, one for $a$ and one for $b$

**6. In the 1 1 0 detector, why does the output $z$ use a logic element with its mux bit at 0?**

A) $z$ depends only on the current state, so it needs no storage of its own\
B) Mux bit 0 makes the flip-flop update on the falling edge\
C) $z$ needs more inputs than a LUT has\
D) Moore outputs must always be registered

## Answer Explanations

**1. C.** Row 0 ($AB = 00$) and row 3 ($AB = 11$) give 1, and the mixed rows give 0: the output is 1 when $A$ and $B$ are equal, which is XNOR. AND (A) would be 0, 0, 0, 1; XOR (B) is 0, 1, 1, 0; NOR (D) is 1, 0, 0, 0.

**2. C.** A $k$-input LUT has one bit per row of the truth table, $2^k$ rows, so $2^5 = 32$ bits. Five (A) is the number of inputs, not bits. 4,294,967,296 (D) is $2^{32}$, the number of different functions those 32 bits can hold.

**3. D.** Any function of four inputs fits in one four-input LUT, however many gates it would take, so A, B and C each cost one LUT. A function of five inputs does not fit, so it needs more than one LUT (for example, two LUTs and a 2:1 mux).

**4. B.** The output mux picks the combinational path straight from the LUT (bit 0) or the registered path through the flip-flop (bit 1). The LUT's inputs choose the row (A); the clock edge (C) and LUT size (D) are not set by this bit.

**5. B.** `a ^ b` is a function of two inputs, so its truth table goes into one LUT. Because it is assigned inside `always @(posedge clk)`, the output must change only on the clock edge, so the mux bit is 1 and the flip-flop path is used. Mux bit 0 (A) is what an `assign` produces.

**6. A.** In a Moore machine the output is a function of the state alone, and the state is already held in the $q_1$ and $q_0$ flip-flops, so $z$ is pure combinational logic: a LUT straight through, mux bit 0. The mux bit does not change the clock edge (B), $z$ uses only two inputs (C), and Moore outputs are not required to be registered (D).

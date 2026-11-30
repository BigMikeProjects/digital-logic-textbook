In <b data-topic="fpga-luts-and-logic-elements">FPGA Lookup Tables and Logic Elements</b> we went inside a logic element: a lookup table, a flip-flop and an output mux. But the FPGA on your Basys 3 board holds much more than logic elements. A design has to get signals from one logic element to the next, read the switches on the board, drive the LEDs, and deliver a clock to every flip-flop at the right time. This topic tours the rest of the chip, then follows one small design through the Vivado steps you click in lab, so you can see what each one does.

## The Whole Chip

The Basys 3 uses a Xilinx Artix-7 FPGA, the XC7A35T, an inexpensive education-grade part that is still very capable. Its fabric is built from the logic elements of Part 1, with one difference: each LUT has six inputs and can also split into two five-input LUTs that share inputs, and each LUT comes with two flip-flops. Around and among those logic elements sit five other kinds of hardware:

| Part of the chip | What it does | On your board's chip |
|---|---|:-:|
| Logic elements | LUTs and flip-flops for your logic | 20,800 LUTs, 41,600 flip-flops |
| Routing | programmable wires between everything | most of the chip's area |
| I/O blocks | connect the pins to the logic | 106 pins |
| Clock network | delivers clocks to every flip-flop | 32 global clock buffers |
| Block RAM | memory | 50 blocks of 36 Kb |
| DSP blocks | multiply-accumulate arithmetic | 90 |
| Clock managers | make new clock frequencies | 5 |

The block RAM and DSP blocks are arranged in columns among the logic tiles. A real chip has thousands of tiles, so any drawing of one shows the plan, not the count.

## Programmable Wiring

Routing is where most of the chip's area goes, and it uses the same idea as everything else in an FPGA: a configuration bit decides. The smallest piece is a **switch point**, a transistor (a pass transistor or transmission gate) placed between two wire segments, with a configuration bit driving its gate. With the bit at 1 the transistor conducts and the two wires are connected; with the bit at 0 they are effectively disconnected. Some FPGAs use small multiplexers instead of single transistors, but either way each choice costs one bit.

Where wire channels cross, switch points are grouped into a **switch box**. A box with four directions, north, east, south and west, has six possible connections: W–E and N–S straight through, and the four turns W–N, W–S, E–N and E–S. Each connection has its own bit. Turning on W–E sends a signal straight across; turning that off and turning on E–N sends it around the corner instead. Setting the right bits in a chain of switch boxes carries a signal from any logic element to any other.

## Why Placement Matters

Every switch box a signal passes through adds resistance and capacitance, and so delay. With illustrative numbers of 0.4 ns per switch box and 0.1 ns per LUT, a route to a nearby logic element through two switch boxes takes

$$0.1 + 2(0.4) = 0.9\ \text{ns},$$

while a route to a logic element across the chip through four switch boxes takes

$$0.1 + 4(0.4) = 1.7\ \text{ns},$$

of which 94% is wiring. In an FPGA the wires, not the logic, usually set how fast a path is. This is why the tools work hard to place connected logic elements close together. You do not have to manage it by hand, but it explains why the same design can meet timing or miss it depending on where its logic lands.

## Configuration Memory

Configuration bits are everywhere: in every LUT, every output mux, every switch box and every I/O block. They are SRAM cells, so they lose their contents when the power goes off, and an unconfigured FPGA does nothing at all. The full set of bits is the **bitstream**; for the XC7A35T it is about 17.5 million bits.

The FPGA reloads its bitstream every time it powers up. The Basys 3 keeps a copy in a flash memory chip next to the FPGA, and a jumper on the board chooses where the FPGA loads from. Set to flash, the board reads the bitstream in, one bit after another, and your design starts running a moment after power-up. In lab, you usually skip the flash: Vivado's Program Device writes the bitstream straight into the FPGA over USB. That is quick, but unplug the board and the design is gone. To keep a design across power cycles, program the flash as well.

## I/O Blocks and Pins

Every pin has an **I/O block** between it and the logic. It holds an input buffer that carries the pin's value into the fabric, an output buffer that drives the pin from the logic, an output enable that turns the output buffer on or off, and a setting for the I/O standard, the voltage levels the pin uses. All of these are configuration bits, and the constraints (`.xdc`) file you write in lab is what sets them:

```text
set_property PACKAGE_PIN V17 [get_ports {sw[0]}]
set_property IOSTANDARD LVCMOS33 [get_ports {sw[0]}]
```

These two lines say that the port `sw[0]` is on pin V17, where the board's first slide switch is wired, and that the pin uses 3.3 V CMOS levels. The switch drives the pin, and the input buffer carries its value into your logic.

One rule decides the output enable: **only one thing may drive a wire at a time.** A pin is a wire shared with the board, and the switch is already driving it, so for an input the FPGA's output buffer must let go of the pin; its output enable is 0. The input buffer only listens, so it never needs to let go. For an output such as `led[0]` on pin U16 the output enable is 1, and the logic drives the LED through the output buffer. You never set the output enable yourself: declare a port `input` or `output` in Verilog, and the tools set it for you.

## The Clock Network

The clock is special. The Basys 3's 100 MHz oscillator enters the FPGA on one pin, W5, and has to reach every flip-flop in your design. If it traveled over ordinary routing, nearby flip-flops would see each edge early and distant ones late. With illustrative numbers, arrival times from 0.6 ns to 3.0 ns give 2.4 ns of **clock skew**, 24% of the 10 ns clock period, which is enough to break the timing assumptions behind every synchronous design (see <b data-topic="clock-skew">Clock Skew</b>).

So the clock gets its own wiring. A **global clock buffer** drives a dedicated clock tree: buffered wiring laid out so that every path from the buffer to a flip-flop has the same length. The edge then arrives everywhere at nearly the same time, and the skew is close to zero. This wiring is used only for clocks, and the tools put your clock on it automatically.

## Hard Blocks

A LUT can implement any function of its inputs, so in principle anything can be built from LUTs and flip-flops. But some jobs are so common, and take so many LUTs, that the chip makers build them directly into the silicon. These **hard blocks** are fixed circuits rather than circuits made from LUTs, though they still take configuration settings.

- **DSP blocks** (digital signal processing) are **multiply-accumulate** units: each clock they compute $P = P + A \times B$, with a 25 × 18 multiplier feeding a 48-bit running sum. That is the core operation of digital filters and dot products. Built from LUTs, a multiplier that size would take hundreds of them; here it is one block, and your chip has 90.
- **Block RAM** holds memory, 36,864 bits per block. Built from flip-flops, one block would use 36,864 of the chip's 41,600 flip-flops, 89% of them. Your chip has 50 blocks. When an FSMD design needs a table of constants, block RAM is where it can live.
- **Clock managers** make new clock frequencies from the board's 100 MHz oscillator, multiplying and dividing it, for example to the roughly 25 MHz a VGA display needs. Your chip has 5.

The synthesis tools use these blocks when your Verilog calls for them, for example a multiplication or a large memory array.

## From Verilog to Bitstream

The Vivado steps you click in lab each perform one of the jobs above. To see them in order, follow the 1 1 0 sequence detector from Part 1, written with the template from <b data-topic="fsm-coding-template">FSM Coding Template</b> and a `case ({state, x})` that has one arm per arc:

```verilog
module detect110 (
    input  wire clk, reset, x,
    output wire z
);
    reg [1:0] state;
    always @(posedge clk) begin
        if (reset) state <= 2'b00;
        else case ({state, x})
            3'b00_0: state <= 2'b00;
            3'b00_1: state <= 2'b01;
            3'b01_0: state <= 2'b00;
            3'b01_1: state <= 2'b10;
            3'b10_0: state <= 2'b11;
            3'b10_1: state <= 2'b10;
            3'b11_0: state <= 2'b00;
            3'b11_1: state <= 2'b01;
        endcase
    end
    assign z = (state == 2'b11);
endmodule
```

Simulating it in Icarus Verilog with the input 1 1 0 1 1 0 0 confirms that it detects the sequence twice:

```text
clock 1: x = 1  state = 01  z = 0
clock 2: x = 1  state = 10  z = 0
clock 3: x = 0  state = 11  z = 1
clock 4: x = 1  state = 01  z = 0
clock 5: x = 1  state = 10  z = 0
clock 6: x = 0  state = 11  z = 1
clock 7: x = 0  state = 00  z = 0
```

The constraints file assigns its ports to the board: `clk` to W5, `reset` to the center button U18, `x` to switch `sw[0]` on V17 and `z` to `led[0]` on U16. Then:

1. **Run Synthesis** turns the Verilog into LUTs and flip-flops: three LUTs (next $q_1$, next $q_0$ and $z$) and two flip-flops, holding the same bits worked out in Part 1. The reset uses the flip-flops' own synchronous reset input, so the LUTs still need only $q_1$, $q_0$ and $x$.
2. **Run Implementation** first **places** each logic element on a tile, out of thousands, keeping connected ones close; then **routes** every net through the switch boxes, turning each connection into switch bits; then runs **timing analysis**.
3. **Timing analysis** finds the slowest path from one flip-flop to the next and compares it with the clock period. With the illustrative numbers and a path through four switch boxes,
$$t_{\mathrm{co}} + \text{wiring} + t_{\mathrm{LUT}} + t_{\mathrm{su}} = 0.5 + 1.6 + 0.1 + 0.1 = 2.3\ \text{ns},$$
against a 10 ns period at 100 MHz. The difference, $10 - 2.3 = 7.7$ ns, is the **slack**. Positive slack on every path means the design meets timing; negative slack shows up as a timing error in the report.
4. **Generate Bitstream** collects every configuration bit from every step, LUT contents, mux bits, switch bits and I/O settings, into one file.
5. **Program Device** sends that file over USB, and the detector runs on the board: flip `sw[0]` through 1, 1, 0 and `led[0]` lights.

Real tools do far more than this, but every step is one of the pieces of hardware described in this topic and its Part 1.

## Key Takeaways

- An FPGA holds logic elements plus routing, I/O blocks, a clock network and hard blocks; routing takes most of the area.
- Switch points are transistors set by configuration bits; switch boxes chain them so a signal can reach any logic element.
- Wiring delay usually exceeds logic delay, so placing connected logic close together matters for timing.
- Configuration bits are SRAM: the bitstream reloads at every power-up, from the board's flash or from Vivado over USB.
- An I/O block's output enable follows one rule, only one thing may drive a pin; the `.xdc` file and port directions set it.
- The clock uses a dedicated, balanced tree so it reaches every flip-flop with almost no skew.
- Hard blocks (DSP multiply-accumulate units, block RAM, clock managers) do common jobs that LUTs do badly.
- Vivado's flow is synthesis, placement, routing, timing analysis (slack) and bitstream generation.

## Review Questions

**1. A switch box's W–E bit is 0 and its W–N bit is 1. A signal arrives from the west. Where does it go?**

A) East only\
B) North only\
C) East and north\
D) Nowhere; a switch box needs two bits on to pass a signal

**2. With 0.4 ns per switch box and 0.1 ns per LUT, how long does a LUT-to-LUT path through five switch boxes take?**

A) 0.5 ns\
B) 2.0 ns\
C) 2.1 ns\
D) 2.4 ns

**3. You program your Basys 3 from Vivado, unplug it, and plug it back in. What happens?**

A) The design runs again, because configuration bits are kept in the LUTs\
B) The design is gone, unless it was also written to the board's flash\
C) The design runs again, because Vivado writes to flash by default\
D) The FPGA runs a random configuration until it is reprogrammed

**4. For a port declared `input` and assigned to a switch, what is the output enable of that pin's I/O block, and why?**

A) 1, so the input buffer can read the pin\
B) 1, so the switch can drive the logic directly\
C) 0, because the switch is already driving the pin and only one thing may drive it\
D) 0, because inputs have no I/O block

**5. Why does the clock travel on a dedicated clock tree instead of ordinary routing?**

A) The tree is shorter than any ordinary route\
B) Every path in the tree has the same length, so the edge reaches every flip-flop at nearly the same time\
C) Ordinary routing cannot carry a 100 MHz signal\
D) The tree removes the need for flip-flops to have a setup time

**6. A timing report shows a slowest flip-flop-to-flip-flop path of 12.5 ns on a 100 MHz clock. What does this mean?**

A) Slack is +2.5 ns, and the design meets timing\
B) Slack is −2.5 ns, and the design does not meet timing at 100 MHz\
C) The design needs more LUTs\
D) The bitstream is too large for the chip

## Answer Explanations

**1. B.** Each connection in a switch box has its own bit. With W–E off and W–N on, the signal from the west turns north and does not continue east (A, C). One bit is enough to make one connection (D).

**2. C.** Five switch boxes at 0.4 ns each is 2.0 ns of wiring, plus 0.1 ns for the LUT: 2.1 ns. Answer B leaves out the LUT, A counts only the switch boxes at 0.1 ns each, and D counts the LUT as a sixth switch box (6 × 0.4 = 2.4 ns).

**3. B.** Configuration bits are SRAM, so they are lost at power-off. Program Device writes them into the FPGA over USB only; to have the design load at power-up, the bitstream must also be written to the board's flash and the jumper set to load from it. The LUT bits are part of that same SRAM (A), and the FPGA does nothing useful until it is configured (D).

**4. C.** The switch already drives the pin, so the FPGA's output buffer must let go of it to avoid two drivers fighting: output enable 0. The input buffer reads the pin regardless of the output enable (A); the switch reaches the logic through the input buffer, not directly (B); and every pin has an I/O block (D).

**5. B.** The tree is balanced: every path from the global clock buffer to a flip-flop has the same length, so the skew is close to zero. It is not necessarily shorter than every ordinary route (A), ordinary routing can carry the signal but with different delays to different flip-flops (C), and setup time still applies to every flip-flop (D).

**6. B.** At 100 MHz the clock period is 10 ns, so slack is $10 - 12.5 = -2.5$ ns. Negative slack means the path is too slow for the clock, and the report flags a timing error; the fix is a slower clock or a shorter path, not more LUTs (C). The bitstream size is fixed by the chip, not the design (D).

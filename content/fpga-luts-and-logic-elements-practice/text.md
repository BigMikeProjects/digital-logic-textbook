## Practice Homework

This page works differently from the other topics in the Infobook. It is not a reading. It is homework: a set of practice problems to work on your own after you have studied FPGA Lookup Tables and Logic Elements. There is no new material here. Each problem asks you to take a state machine all the way to the configuration bits of an FPGA, and the panel above checks you one step at a time rather than doing the work for you.

Work the problems in order with paper and pencil. Try every step yourself before you open its hint, and open a step's worked solution only once you have an answer of your own to compare it with. Problem 1 is a warm-up and Problem 5 is the hardest.

## About the Set

Every problem builds a finite state machine from logic elements. A logic element is a four-input lookup table (LUT), a D flip-flop and an output mux, and one configuration bit, the mux bit, chooses whether the output comes through the flip-flop or straight from the LUT. Each state bit gets a logic element with its mux bit at 1, and each output gets one with its mux bit at 0. The work is deciding which signals address each LUT and then filling in its bits.

Three problems use a binary state assignment and two use one-hot, so you can compare the two on the same kind of machine. With binary, every LUT is addressed by all the state bits and the input, and its bits are one column of the next state table. With one-hot, there is one flip-flop per state, and each D input is written straight from the arcs that arrive at its state, as in One Hot State Assignment. Each LUT then needs only the signals in its own equation, so the LUTs are smaller but there are more of them. Page 0 of the panel lists the conventions that make every answer unique, such as what an unused binary code does and the order in which a LUT's inputs are listed.

Each problem ends by clocking the given input through the machine, starting in S0, so you can check your LUT bits against the state sequence and the output.

## The Five Problems

Each problem adds one new thing to handle.

| Problem | Machine | What it adds |
|:-:|---|---|
| 1 | Up/down counter, binary | Warm-up: three states, with one unused code |
| 2 | Up/down counter, one-hot | The same machine as Problem 1, built one-hot |
| 3 | 1 0 0 1 detector, binary | A Mealy output, so the output's LUT reads the input too |
| 4 | 1 1 0 detector, one-hot | A state with three arcs into it, so its LUT uses all four inputs |
| 5 | Six-state up/down counter, binary | Three state bits and the input fill every LUT, with two unused codes |

## Working a Problem

Each problem page has five step cards, numbered 0 to 4 to match the method on page 0: understand the problem, plan the logic elements, write the next state table or the D equations, fill the LUTs, and clock the machine. Every card starts empty. Work each step on paper first, then use the card's buttons:

- **Hint** gives a nudge for that step without filling anything in.
- **Show** reveals the worked step, so you can compare it with yours.

**Next hint** walks through every hint and step in order, one press at a time, and **Final answer** shows all five steps at once.

The panel is easiest to use at full size. Use the **Open full screen** button below it.

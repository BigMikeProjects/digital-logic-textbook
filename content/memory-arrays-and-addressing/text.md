Anyone who has written a program already has a working picture of memory: a long array of values, each reached by its index. That picture is close to how the hardware is organized, and this topic makes it precise. <b data-topic="memory-hierarchy">The Memory Hierarchy</b> described memory from the outside, as levels that differ in size and speed; here we look inside one. Whatever it is built from, a memory has the same simple organization: rows of bits, and a number called the **address** that picks one row. The same organization shows up in parts already met in this course, such as the lookup table in <b data-topic="fpga-luts-and-logic-elements">FPGA Lookup Tables and Logic Elements</b> and the block RAM on the Basys 3's FPGA.

## Rows, Words and Addresses

Picture a memory as a table with one row per stored value. Each row is a **word**: the group of bits that is read or written together. The example in this topic holds 16 words of 8 bits each, written **16 × 8** (rows × width) and read "sixteen by eight." The contents below are illustrative, chosen so that every row is different:

| Address (binary) | Row | Word (hex) | Word (binary) |
|:-:|:-:|:-:|:-:|
| 0000 | 0 | 3C | 0011 1100 |
| 0001 | 1 | 81 | 1000 0001 |
| 0010 | 2 | 5A | 0101 1010 |
| 0011 | 3 | F0 | 1111 0000 |
| 0100 | 4 | 0F | 0000 1111 |
| 0101 | 5 | 99 | 1001 1001 |
| 0110 | 6 | 2D | 0010 1101 |
| 0111 | 7 | C3 | 1100 0011 |
| 1000 | 8 | 24 | 0010 0100 |
| 1001 | 9 | 18 | 0001 1000 |
| 1010 | 10 | E7 | 1110 0111 |
| 1011 | 11 | 42 | 0100 0010 |
| 1100 | 12 | BD | 1011 1101 |
| 1101 | 13 | 7E | 0111 1110 |
| 1110 | 14 | 01 | 0000 0001 |
| 1111 | 15 | D5 | 1101 0101 |

Reading the memory means putting an address on its address inputs, $A_3 A_2 A_1 A_0$, and watching **Data out**. Address 0110 is row 6, so Data out shows 2D. Address 1101 is row 13, and Data out shows 7E. Address 0010 is row 2: 5A. The address is simply the row number written in binary, with $A_3$ as the most significant bit, so changing $A_3$ moves the selected row by 8, $A_2$ by 4, $A_1$ by 2 and $A_0$ by 1.

The number of address bits sets how many words a memory can have. With $n$ address bits there are $2^n$ different addresses, so

$$\text{number of words} = 2^n.$$

Four bits give $2^4 = 16$ words, which is exactly this memory. Going the other way, a memory with 1,024 words needs $\log_2 1024 = 10$ address bits. Adding one address bit doubles the number of words.

## Inside: a Decoder Picks the Row

How does a 4-bit number turn into "row 6 and no other"? With a part already in this course: the decoder from <b data-topic="decoders">Decoders</b>. A 4-to-16 decoder takes the four address bits and drives sixteen outputs, one per row, called **word lines**. The decoder's outputs are **one-hot**: exactly one word line is 1 and the other fifteen are 0.

| Address $A_3 A_2 A_1 A_0$ | Word line that is 1 | Data out |
|:-:|:-:|:-:|
| 0110 | 6 | 2D |
| 1101 | 13 | 7E |
| 0010 | 2 | 5A |

Running down the array, crossing every row, are eight **bit lines**, one per bit of the word. The single active word line connects its row's eight bits to the bit lines, and the bit lines carry those values to Data out. Every other row is disconnected, because its word line is 0. Each bit line is therefore a shared wire with sixteen possible drivers, only one of which may drive it at a time, which is the same situation a bus built from <b data-topic="tri-state-buffers">Tri-State Buffers</b> handles. This is a high-level model; real memories add sensing and timing circuits that depend on the cell type, but the organization is the same. So the decoder does the choosing and the bit lines do the carrying; the cells themselves only have to hold a bit and connect it when told. How a single cell holds its bit is the subject of <b data-topic="static-and-dynamic-memory">Static versus Dynamic Memory</b>.

## Writing, Then Reading

A memory that can only be read is useful (that is a ROM, covered in <b data-topic="nonvolatile-memory">Nonvolatile Memory: ROM and Flash</b>), but most memories also store new values. That takes two more connections: an 8-bit **Data in** port and a **write enable**, WE. The rule is one line per setting:

| WE | What happens at the addressed word | Every other word |
|:-:|---|---|
| 1 | Data in is written into it | unchanged |
| 0 | it is read to Data out | unchanged |

Walk through it with the address set to 5 and Data in set to A7. With WE = 1, A7 replaces the 99 stored in row 5. Nothing else in the memory changes: the decoder enabled only row 5, so only row 5 could take the new value. Setting WE = 0 turns the same address into a read, and Data out shows A7, the value just written. Changing the address to 9 reads 18, and going back to 5 still reads A7: the write changed one word, and that word keeps its new value until it is written again.

Exactly *when* a write takes effect, relative to a clock and to the address and data settling, matters a great deal in a real design. That is the subject of <b data-topic="memory-read-write-timing">Memory Read and Write Timing</b>; here the rule above is enough.

## A Memory in Verilog

Verilog describes a memory as an array of registers. The declaration `reg [7:0] mem [0:15];` reads as "16 words, numbered 0 to 15, each 8 bits wide." Indexing the array with the address reads a word, and assigning to an indexed word writes it:

```verilog
module mem16x8 (
    input  wire       clk,
    input  wire       we,      // write enable: 1 = write, 0 = read only
    input  wire [3:0] addr,    // 4 address bits pick one of 16 words
    input  wire [7:0] din,     // Data in
    output wire [7:0] dout     // Data out
);
    reg [7:0] mem [0:15];      // 16 words, 8 bits each

    assign dout = mem[addr];   // read: the addressed word goes to Data out

    always @(posedge clk)
        if (we)
            mem[addr] <= din;  // write: only the addressed word changes
endmodule
```

The write is tied to a clock edge, as it is in FPGA block RAM and in the synchronous designs written in lab; the timing topic explains why. Loaded with the contents in the table above, a testbench that reads rows 6, 13, 2 and 5, writes A7 to address 5, and then reads addresses 5 and 9 prints (Icarus Verilog):

```text
read  addr 0110 -> 2d
read  addr 1101 -> 7e
read  addr 0010 -> 5a
read  addr 0101 -> 99
write addr 0101 <- a7
read  addr 0101 -> a7
read  addr 1001 -> 18
```

Notice that nothing in the module mentions a decoder. Synthesis tools recognize the array-and-index pattern and build the addressing for you, or map the whole array onto a block RAM.

## Capacity: Bits and Bytes

The size of a memory is its number of rows times its width:

$$\text{capacity} = \text{words} \times \text{bits per word} = 16 \times 8 = 128 \text{ bits}.$$

Eight bits make one **byte**, so the same memory holds $128 / 8 = 16$ bytes. Because this memory happens to be 8 bits wide, each address holds exactly one byte. That is a property of this memory, not a rule.

Words are often wider. Consider a memory of 8 words × 32 bits. Each word is $32 / 8 = 4$ bytes, the capacity is $8 \times 32 = 256$ bits $= 32$ bytes, and $\log_2 8 = 3$ address bits pick one of the 8 words. The memory still reads or writes a whole 32-bit word at a time. A processor, however, usually numbers every *byte*, so in its view word 0 covers bytes 0–3, word 1 starts at byte 4, word 2 at byte 8, and in general word $n$ starts at byte $4n$:

| Word address | Byte addresses | Bits |
|:-:|:-:|:-:|
| 0 | 0–3 | 32 |
| 1 | 4–7 | 32 |
| 2 | 8–11 | 32 |
| ⋮ | ⋮ | ⋮ |
| 7 | 28–31 | 32 |

## Reading the Units

Memory sizes are quoted in both bits and bytes, and the two differ by a factor of eight, so the units are worth reading carefully. A lowercase **b** means bits and an uppercase **B** means bytes. In memory sizes, **K** means $2^{10} = 1{,}024$, not 1,000 (and M means $2^{20}$, G means $2^{30}$).

Memory chips and FPGA block RAM are usually rated in bits; computer memory and files are rated in bytes. Converting between them:

| Rated as | In bits | In bytes |
|---|:-:|:-:|
| Block RAM on the Basys 3's FPGA: 36 Kb | 36 × 1,024 = 36,864 bits | 4,608 bytes = 4.5 KB |
| A 1K × 32 memory: 32 Kb | 1,024 × 32 = 32,768 bits | 4,096 bytes = 4 KB |
| An 8 GB laptop | 8 GB × 8 = 64 Gb | 8 GB |

Reading "36 Kb" as 36 kilobytes overstates the block RAM by a factor of eight, which is one of the most common mistakes when reading a datasheet.

## Key Takeaways

- A memory is an array of rows called words; the address picks one word, and a memory with $n$ address bits holds $2^n$ words.
- A memory is described as rows × width: a 16 × 8 memory has 16 words of 8 bits each.
- Inside, a decoder turns the address into one-hot word lines; the selected row drives the bit lines to Data out.
- With write enable WE = 1, Data in replaces the addressed word and every other word is unchanged; with WE = 0, the addressed word is read.
- In Verilog, `reg [7:0] mem [0:15];` declares a 16 × 8 memory; `mem[addr]` reads and `mem[addr] <= din` writes.
- Capacity = words × width in bits; divide by 8 for bytes. Lowercase b is bits, uppercase B is bytes, and K is 1,024.

## Review Questions

**1. A memory has 12 address bits. How many words does it hold?**

A) 12\
B) 144\
C) 4,096\
D) 1,024

**2. In the 16 × 8 memory of this topic, which address selects row 13?**

A) 1011\
B) 1101\
C) 0111\
D) 1110

**3. What does the decoder inside a 16 × 8 memory produce for any one address?**

A) Eight bit lines, all set to 1\
B) Sixteen word lines with exactly one of them set to 1\
C) The binary row number on four word lines\
D) Sixteen word lines with exactly one of them set to 0

**4. Row 5 holds 99 and row 9 holds 18. With the address at 5, Data in = A7 and WE = 1, a write takes place. The address is then changed to 9 with WE = 0. What does Data out show?**

A) A7\
B) 99\
C) 18\
D) 00

**5. A memory is 2K × 16. What is its capacity in bytes?**

A) 32 KB\
B) 2 KB\
C) 4 KB\
D) 32 Kb

**6. A datasheet lists a memory as 64 Kb. How many bytes does it hold?**

A) 64,000\
B) 65,536\
C) 8,000\
D) 8,192

## Answer Explanations

**1. C.** $n$ address bits pick one of $2^n$ words, and $2^{12} = 4{,}096$. Answer A counts the address bits themselves, B squares them, and D is $2^{10}$.

**2. B.** The address is the row number in binary: $13 = 8 + 4 + 1 = 1101$. Answer A is 11, C is 7 and D is 14.

**3. B.** The decoder's outputs are one-hot: exactly one of the sixteen word lines is 1, and it selects one row. The bit lines (A) carry the stored values, not the selection; a binary row number (C) is the address the decoder starts from; and D describes an active-low decoder, not the one in this memory.

**4. C.** The write changed only row 5 (99 → A7). Address 9 was never written, so it still reads 18. A7 (A) would be read back from address 5; 99 (B) is row 5's old value.

**5. C.** $2\text{K} \times 16 = 2{,}048 \times 16 = 32{,}768$ bits, and $32{,}768 / 8 = 4{,}096$ bytes = 4 KB. Answer D is the same capacity in bits (32 Kb), and A reads those bits as bytes.

**6. D.** $64\ \text{Kb} = 64 \times 1{,}024 = 65{,}536$ bits, and $65{,}536 / 8 = 8{,}192$ bytes (8 KB). Answer B is the size in bits, read as bytes; A and C use K = 1,000.

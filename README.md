# Helio 2400 on the Digilent Arty S7-25

The [Helio 2400 CPU](https://github.com/Crumararen/Helio-2400-CPU) by Crumararen, running on a
**Digilent Arty S7-25** (Spartan-7 XC7S25-1CSGA324C), tested on the board.

The CPU files at the top of this repository (`cpu.v`, `clu.v`, `lsu.v`, `alu.v`, `LICENSE`) are copied
unmodified from Helio-2400-CPU commit `b32a3b8` (Apache-2.0). The board port is in
[boards/arty_s7/](boards/arty_s7/): a small SoC around the CPU (16 KB block RAM, a memory controller
following the CPU README's handshake, a memory-mapped UART and LEDs), an assembler for the 31-instruction
ISA, a self-checking test program, an Icarus Verilog testbench and the Vivado build.

## Board result

UART capture from the board, 115200 8N1 on the Arty's USB serial port, right after loading the bitstream
(full file: [boards/arty_s7/board_uart_capture.txt](boards/arty_s7/board_uart_capture.txt)):

```
Helio 2400 self-test
ADD P
SUB-wrap P
ADD-24b P
MUL P
MUL-lo32 P
DIV P
MOD P
DIV0 P
MOD0 P
...
CALL-recursive-sum10 P
PUSH/POP-LIFO1 P
stack-hi-half P
STORE-LOAD-word P
LOAD-byte-odd P
STORE-byte-odd P
WCHR P
RCHR-addr-dest P
RND16<=FFFF P

HELIO 2400 OK
HELIO 2400 OK
...
```

All 48 checks pass and no check fails. After the checks, one LED walks across LD2..LD5 every 0.3 s; BTN0
restarts the program. Interrupts/IRET and HALT are not tested (the IRQ input is tied low).

| | |
|---|---|
| Clock | 12 MHz board oscillator, no MMCM |
| LUTs | 1,753 (12 %) |
| FFs | 1,249 |
| Block RAM | 4 tiles (16 KB RAM) |
| DSP | 0 (MUL/DIV are shift-add) |
| Timing | met, WNS +62 ns at 12 MHz (about 48 MHz possible) |

## Build and load

See [boards/arty_s7/README.md](boards/arty_s7/README.md) for the memory map, simulation and build commands.
`boards/arty_s7/helio_arty_s7.bit` is the tested bitstream. Load it into the FPGA's configuration memory
(volatile, the flash is not written):

```
openFPGALoader -b arty_s7_25 boards/arty_s7/helio_arty_s7.bit
```

## Licence

Apache-2.0, as the CPU ([LICENSE](LICENSE)). The CPU is Crumararen's work; the board port files in
`boards/arty_s7/` are by AssassinK786.

## Register Map
Base address of the apb peripheral will be determined by SoC integration team.

| Offset | Register name    | Read/Write | Reset value  |
| ------ | ---------------- | ---------- | ------------ |
| `0x00` | NAND_NOR_CONTROL | R/W        | `0x00000000` |
| `0x04` | NAND_NOR_INPUT   | R/W        | `0x00000000` |
| `0x08` | NAND_NOR_OUTPUT  | R          | `0x00000001` |
| `0x0C` | XOR_BUF_CONTROL  | R/W        | `0x00000000` |
| `0x10` | XOR_BUF_INPUT    | R/W        | `0x00000000` |
| `0x14` | XOR_BUF_OUTPUT   | R          | `0x00000000` |
| `0x18` | CRC_CONTROL      | R/W        | `0x00000000` |
| `0x1C` | CRC_CONFIG       | R/W        | `0x00000000` |
| `0x20` | CRC_STATUS       | R          | `0x00000000` |
| `0x24` | CRC_INPUT        | R/W        | `0x00000000` |
| `0x28` | CRC_OUTPUT       | R          | `0x00000000` |

### NAND_NOR_CONTROL
* Bit 0: controls the orientation of the power rails to the NAND/NOR gate.
  * 0: Logic gate will function as a NAND (O = ~(A & B)).
  * 1: Logic gate will function as a NOR (O = ~(A | B)).

### NAND_NOR_INPUT
* Bit 0: Controls input A to the NAND/NOR gate.
* Bit 1: Controls input B to the NAND/NOR gate.

### NAND_NOR_OUTPUT
* Bit 0: This is the output of the NAND/NOR gate.

### XOR_BUF_CONTROL
* Bit 0: Controls the orientation of the power rails to the XOR/BUF gate.
  * 0: Logic gate will function as a BUF (O = A).
  * 1: Logic gate will function as a XOR (O = A ^ B).

### XOR_BUF_INPUT
* Bit 0: Controls input A to the XOR/BUF gate. This is the input that will be buffered in BUF configuration.
* Bit 1: Controls input B to the XOR/BUF gate.

### XOR_BUF_OUTPUT
* Bit 0: This is the output of the XOR/BUF gate. When in BUF mode, this is the same as input A.

### CRC_CONTROL
* Bit 0: Start bit. A write of 1 sends the start command to the CRC generator. Will be reset to 0 after completion of one CRC calculation.
* Bit 1: Reset bit. A write of 1 sends the reset signal to the CRC registers, clearing the internal state of the machine. Always read as 0.

### CRC_CONFIG
* Bits [31:0]: Each bit sets the orientation of one XOR/BUF gate in the CRC generator module. The value of these bits determines the polynomial function to be executed by the CRC generator.
  * 0: The XOR/BUF gate will function as a buffer.
  * 1: The XOR/BUF gate will function as an xor.

### CRC_STATUS
* Bit 0: Ready bit. This bit will be 1 when the CRC generator is done with a calculation and valid data may be read from CRC_OUTPUT register. While this bit is 0, CRC_INPUT should not be written to and CRC_OUTPUT will not be valid.

### CRC_INPUT
* Bits [31:0]: This is input word to the CRC generator module.

### CRC_OUTPUT
* Bits [31:0]: This is the output word from the CRC generator module.
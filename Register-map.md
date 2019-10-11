## Register Map
Base address of the apb peripheral will be determined by SoC integration team.

| Offset | Register name    | Reset value  |
| ------ | ---------------- | ------------ |
| `0x00` | NAND_NOR_CONTROL | `0x00000000` |
| `0x04` | NAND_NOR_INPUT   | `0x00000000` |
| `0x08` | NAND_NOR_OUTPUT  | `0x00000001` |
| `0x0C` | XOR_BUF_CONTROL  | `0x00000000` |
| `0x10` | XOR_BUF_INPUT    | `0x00000000` |
| `0x14` | XOR_BUF_OUTPUT   | `0x00000000` |
| `0x18` | CRC_CONTROL      | `0x00000000` |
| `0x1C` | CRC_STATUS       | `0x00000000` |
| `0x20` | CRC_INPUT        | `0x00000000` |
| `0x24` | CRC_OUTPUT       | `0x00000000` |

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
* Bit 0:

### CRC_STATUS
* Bit 0: 

### CRC_INPUT
* Bits [31:0]: This is input word to the CRC generator module.

### CRC_OUTPUT
* Bits [31:0]: This is the output word from the CRC generator module.
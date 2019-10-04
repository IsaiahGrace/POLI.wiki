## Design Log
 1. What have you done recently? (Post interesting plots or schematics or photos)
 2. What will you do before the next progress check?
 3. What are you unsure about?

## Isaiah Grace
 1. What have you done recently? (Post interesting plots or schematics or photos)
    * Wrote control_register interface file
    * Wrote an outline of register_file module code
    * Updated apb_slave module logic
    * Created simulation files for XOR_BUF to simulate the functionality of the gates
    * Adapted John's simulation files for NAND_NOR: Fixed typo's and standardized module names
    * Added assertions to XOR_BUF and NAND_NOR simulation files to ensure that Vxx != Vyy (outputs would be invalid in this situation)
 2. What will you do before the next progress check?
 3. What are you unsure about?

## John Martinuk

1. What have you done recently?
    * Created systemVerilog source for NAND/NOR Gate /src
    * Finished layout of both analog and digit NAND/NOR gate implementations. DRC, LVS, and PEX results can be found at /Oct 4/John
    * Still working on systemVerilog source and testbench for 32-bit CRC generator /src

2. What will you do before the next progress check?
    * The voltage and timing characteristic will be collected with liberate and the abstract for the cell will be complete
    * crc32.sv and crc32_tb.sv will done

3. What are you unsure about?
    * How to use Liberate to collect the voltage and timing characteristics, but we have collected resources/ documentation from Dr. Swabbey to supplement the lack of experience with this process.

## Brian Graves
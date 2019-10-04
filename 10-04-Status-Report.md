## Design Log
 1. What have you done recently? (Post interesting plots or schematics or photos)
 2. What will you do before the next progress check?
 3. What are you unsure about?

## Isaiah Grace
 1. What have you done recently? (Post interesting plots or schematics or photos)
    * Wrote control_register interface file
    * Wrote an outline of register_file module code
    * Created a register mapping for the apb_slave (see apb_slave_if.vh)
    * Figured out RTL simulation workflow with Questa Sim (Using adapted ECE 437 simulation process)
    * Updated apb_slave module logic
    * Created simulation files for XOR_BUF to simulate the functionality of the gates
    * Adapted John's simulation files for NAND_NOR: Fixed typo's and standardized module names
    * Added assertions to XOR_BUF and NAND_NOR simulation files to ensure that Vxx != Vyy (outputs would be invalid in this situation)
 2. What will you do before the next progress check?
    * Working demonstration of register file logic
    * Testbench for register file
    * Beginning of testbench to display functionality of entire POLI logic
 3. What are you unsure about?
    * How will I simulate mapped modules?
    * What work do I need in order to interface with the Concertal tools?

## John Martinuk

1. What have you done recently?
    * Created systemVerilog source for NAND/NOR Gate ( https://github.com/IsaiahGrace/POLI/tree/master/src )
    * Finished layout of both analog and digit NAND/NOR gate implementations. DRC, LVS, and PEX results can be found at ( https://github.com/IsaiahGrace/POLI/tree/master/Oct%204/John )
    * Still working on systemVerilog source and testbench for 32-bit CRC generator ( https://github.com/IsaiahGrace/POLI/tree/master/src )

2. What will you do before the next progress check?
    * The voltage and timing characteristic will be collected with liberate and the abstract for the cell will be complete
    * crc32.sv and crc32_tb.sv will done

3. What are you unsure about?
    * How to use Liberate to collect the voltage and timing characteristics, but we have collected resources/ documentation from Dr. Swabbey to supplement the lack of experience with this process.

## Brian Graves
1. What have you done recently?
   * Completed XOR polymorphic logic schematic.
    [XOR Schematic] (https://drive.google.com/open?id=1WXHPHTCz90IawlIeWVazUVBZ5ZaxMyG9)
   * Tested XOR schematic and made sure it worked across appropriate voltages.
    [sample XOR test case 0V B input A 0-1.2V] (https://drive.google.com/open?id=1417Gfwgd6709Bli5mP4_UhMv7_FcdBWr) 
   * Began working with layout software Cadence, completed tutorial.
   * Made significant progress on XOR Buffer Layout [In progress Layout]https://drive.google.com/open?id=1tdLjSgw3tokgXUQQlz9-oa4E2W8rcQhU 
 
2. What will you do before next progress check?
   * Complete most of XOR layout (but not have resolved all errors)
3. What are you unsure about? 
   * I require a lot more training before I can comfortably use cadence to construct layouts.  
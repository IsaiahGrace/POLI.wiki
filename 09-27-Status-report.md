## Design Log
 1. What have you done recently? (Post interesting plots or schematics or photos)
 2. What will you do before the next progress check?
 3. What are you unsure about?

## Isaiah Grace
 1. What have you done recently? (Post interesting plots or schematics or photos)
    * Wrote APB slave interface file
    * Wrote POLI types package file
 2. What will you do before the next progress check?
    * Work out simulation of SystemVerilog code workflow (have a coherent testbench simulation running)
    * Completion of APB slave module logic (rev 1)
    * Create an APB Slave test-bench that demonstrates correct and incorrect use cases
 3. What are you unsure about?
    * What workflow will we use to simulate and synthesize our SystemVerilog code? I have access to 437 workflows, and also SoCET workflows. What makefile/tcl scripts will we use?

[Sample image](https://drive.google.com/file/d/1phD8HHWj3Pzx2hLBWKceo4csSC8_r7FA/view?usp=sharing)

## John Martinuk
 1. What have you done recently?
      a. Created systemVerilog source for NAND/NOR Gate 
      (https://github.com/IsaiahGrace/POLI/tree/master/Sep27/John/Polymorphic_NAND_NOR/systemVerilog)

      b. Working through DRC errors with placing NMOS and PMOS transistors too close to one another
      (https://github.com/IsaiahGrace/POLI/tree/master/Sep27/John/Polymorphic_NAND_NOR/layout) 

      c. Still working on systemVerilog source for 32-bit CRC generator
      (https://github.com/IsaiahGrace/POLI/tree/master/Sep27/John/32bit_crc_generator) 
 
2. What will you do before the next progress check?
      a. DRC and LVS will be complete for NAND/NOR layout
      b. crc32.sv revision 1 will done 

 3. What are you unsure about?
      a. How to use Liberate to collect the voltage and timing characteristics, but we have collected resources/ 
      documentation from Dr. Swabbey to supplement the lack of experience with this process.  





## Brian Graves
1. What have you done recently?
   * Completed XOR polymorphic logic schematic.
    [XOR Schematic] (https://drive.google.com/open?id=1WXHPHTCz90IawlIeWVazUVBZ5ZaxMyG9)
   * Tested XOR schematic and made sure it worked across appropriate voltages.
    [sample XOR test case 0V B input A 0-1.2V] (https://drive.google.com/open?id=1417Gfwgd6709Bli5mP4_UhMv7_FcdBWr) 
   * Began working with layout software Cadence, completing tutorial. 
2. What will you do before next progress check?
   * Continue to learn more about Cadence
   * Complete most of XOR layout (but not have resolved all errors)
3. What are you unsure about?
   * How to build a layout. 
   * I require a lot more training before I can comfortably use cadence to construct layouts.        







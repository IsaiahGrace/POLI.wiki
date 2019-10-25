## Isaiah Grace
 1. What have you done recently? (Post interesting plots or schematics or photos)
    * Updates to many of the diagrams on the design doc v3
    * Created a vectorized version of XOR/BUF schematic for presentation
    * Worked with SoCET integration team to plan out peripheral integration
    * Created and started our wiki page in the SoCET team wiki [[https://wiki.itap.purdue.edu/display/ecedesign/Polymorphic+Logic]]
 2. What will you do before the next progress check?
    * Make more user documentation for APB peripheral
    * Create presentation quality views of layouts (if we want to prioritize them)
 3. What are you unsure about?
    * Which kind of FPGA's would be appropriate for our team to purchase for prototyping?

## John Martinuk
 1. What have you done recently? (Post interesting plots or schematics or photos)
    * Conducted transient analysis for the virtuoso schematic of both the NAND/NOR ( [NAND/NOR Transient](https://raw.githubusercontent.com/IsaiahGrace/POLI/master/Pictures/NAND_NOR_functionality1.png) ) and XOR/BUF cells ( [XOR/BUF Transient](https://raw.githubusercontent.com/IsaiahGrace/POLI/master/Pictures/XOR_BUF_functionality.png) )
    * Updated NAND/NOR gate so that it is easier to place and route in a more congested design ( [new layout](https://raw.githubusercontent.com/IsaiahGrace/POLI/master/Pictures/Screenshot-59.png) )
    * Characterized the NAND/NOR and XOR/BUF cells ( [screenshot of liberty file](https://raw.githubusercontent.com/IsaiahGrace/POLI/master/Pictures/Screenshot-65.png) )
    * Place and routed IO Pad test structure ( [zoomed out](https://raw.githubusercontent.com/IsaiahGrace/POLI/master/Pictures/Screenshot-51.png) [zoomed in](https://raw.githubusercontent.com/IsaiahGrace/POLI/master/Pictures/Screenshot-69.png) )
 2. What will you do before the next progress check?
    * Have the apb slave top module integrated in the SoCET Team's build.
 3. What are you unsure about?
    * Finding the best way to not have our cell's optimized out when synthesis comes. Worst case scenario we fix it by hand like we did for the IO pad test structure.
  
## Brian Graves
 1. What have you done recently? (Post interesting plots or schematics or photos)
    * Finished XOR/BUFF characterization tests.
    * Updated diagrams for design doc 3.
    * Updated schematic and layout of XOR/Buff to new version. https://drive.google.com/open?id=1ZP6FffWjCTsceDnK5uUKPVBG-ZiAXJkH https://drive.google.com/open?id=12wbJub88yU3KgrOp3FOWvy9WcZBP7pUl
    * Completed abstaract and characterization for Midterm demo.
    * Prepared midterm demo presentation. 
 2. What will you do before the next progress check?
    * Continue to iterate on XOR/BUFF design to make sure it is optimized. 
    * Look into FPGA's for prototype 
 3. What are you unsure about?
    * How to implement FPGA's for prototypeing
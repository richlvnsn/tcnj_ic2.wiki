Welcome to the tcnj_ic2 wiki!

# Instructions for Creating the Project in Vivado
_Instructions based on Vivado WebPACK version 2016.3_

1. Clone the github repository.
2. Open Vivado and create a new project
3. Continue through the options, creating a name for your project and selecting it as an "RTL project."
4. In the "Add Sources" window click "add files" and navigate to the tcnj_ic2/ directory where the github repo was cloned. Add all files in tcnj_ic2/rtl/ and all files in tcnj_ic2/core/. Make sure to leave the "Copy sources into project" checkbox unchecked if you plan to keep the project in sync with the github repository.
5. In "Add Constraints" click "add files" and add all .xdc files in tcnj_ic2/synth/
6. In "default part" select the xc7a100tcsg324-1 part.
7. Finish creating the project.

## Generating the bitstream and programming a device
1. In the menu along the left-hand side of the GUI, under the "Program and Debug" section, open "Bitstream settings" and click the [...] button to the right of "tcl.pre." Add tcnj_ic2/synth/prehook.tcl. Hit the "OK" button to save this setting.
![Bitstream Settings](https://raw.githubusercontent.com/richlvnsn/tcnj_ic2/master/docs/tutorial/bitstream_prehook.png)
2. Under the "Program and Debug" section select "Generate Bitstream." If Synthesis and Implementation need to be run first, allow it.
3. Connect the Digilent Nexys 4 DDR device to your computer via USB.
4. After the bitstream has been successfully generated, select to "Open Hardware Manager"
5. Select "Open Target" and "Auto Connect" to connect to the device.
6. Select "Program Device"

Additional instructions for optionally programming the EEPROM on-board the Nexys 4 can be found here under "Programming the Nexys4-DDR using Quad SPI": https://reference.digilentinc.com/learn/programmable-logic/tutorials/nexys-4-ddr-programming-guide/start
This allows the FPGA to load the design immediately on startup rather than requiring it to be manually programmed every time it is powered on.

# Running a Behavioral Simulation
1. In the "Sources" window, right click the "sim_1" directory and select "Add sources..."
![Add Simulation Sources](https://raw.githubusercontent.com/richlvnsn/tcnj_ic2/master/docs/tutorial/Add_Sim_Sources.png)
2. Select "add files" and add tcnj_ic2/dv/tb/chip_test.v
3. Select "add files," navigate to tcnj_ic2/dv/hex, set view to all files, and add walking_ones.hex
4. Select "add files" and add tcnj_ic2/dv/wcfg/chip_test_behav.wcfg
5. Select "add files," navigate to tcnj_ic2/dv/tb/rom/ and add all files.
6. In the menu along the left-hand side of the GUI, under the "Simulation" section, go to "Simulation Settings."
7. In the "Simulation" tab, set xsim.simulate.runtime to 8ms. Hit "OK."
![Change Simulation Time](https://raw.githubusercontent.com/richlvnsn/tcnj_ic2/master/docs/tutorial/sim_time.png)
8. Under the "Simulation" section, select "Run Simulation" and choose "Run Behavioral Simulation"



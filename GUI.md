# GUI Overview
The **guiMaker.py** file contains two user interfaces. The flowchart for the standard interface is shown below.
[[/images/standard_interface_flowchart.png|GUI flowchart | width=100]]

The customer requested that the labels of the two interfaces be swapped, so in **guiMaker.py**, please swap the "text" attribute on lines 156-157 for the original design.


## How to Use
1. Download the **recipe files**, **guiMaker.py**, **sensor_motor_control.py**, **menu_32.csv**, **main_10.png**
2. Place downloaded files into same directory on Raspberry Pi 4B
3. Open Terminal 
4. Navigate to proper directory with **cd /** command
5. Type **python guiMaker.py** and press enter

We made a shell script to avoid steps 3-5 by and converting it to an executable script. Then, the GUI can be accessed with a double-click directly from the desktop. 

6. The main window of the GUI will appear on the 7 inch touchscreen if the files were downloaded and placed correctly.
[[/images/main_gui.png|GUI Home | width=100]]

One of the menu pages for the standard interface is shown below.
[[/images/menu_gui.png|GUI Menu | width=100]]
0# The Board Design Files

You'll find the complete set of KiCad 9 files for the Remora1 design in the [directory AART11](https://github.com/adrianblakey/slot-car-ecom/tree/main/AART11). We chose KiCad because it's freely available and there's plenty of information to describe how to use it.

You can modify the design and create your own variation. If you choose to do that we'd like to know about it. Alternatively, if you have issues with the design please file an issue on github and we'll try to address it for you.

It's simple to send this automated design to the JLCPCB to get the boards manufactured. Everything you need to do that is in the "production" directory. This directory is output by the KiCad ["Fabrication Toolkit"](https://github.com/bennymeg/Fabrication-Toolkit) plugin that can be added to your KiCad install. 

The directory contains three files which are important, namely:

  - [AART11.zip](https://github.com/adrianblakey/slot-car-ecom/blob/main/AART11/production/AART11.zip) - the gerber file  
  - [bom.csv](https://github.com/adrianblakey/slot-car-ecom/blob/main/AART11/production/bom.csv)  
  - [positions.csv](https://github.com/adrianblakey/slot-car-ecom/blob/main/AART11/production/positions.csv)  


The process to generate the files in "production" was as follows: 

  - Download and install KiCad on a computer.   
  - Open the software and use the plugin installer to install "Fabrication Toolkit".  
  - Use git to clone the slot-car-ecom git repo.  
  - Navigate to the KiCad files.  
  - Click on the project file to open them in KiCad. 
  - Open the pcb editor.
  - Use the Fabrication Toolkit icon to generate the Gerber, bill of materials (bom) and placement files.

Note: There are a couple of defects in this plugin that incorrectly swaps the columns around in the placement and bom files. The corrected files are checked in to repo. in the "production" directory. Note: this defect might be a result of not setting up the plugin correctly - if you know how to fix it - submit a defect and tell us how.

Note: If you run the design through the pcb design rules checker it might give warning messages. These are generally caused by parts overlapping each other. I was always told "a warning is an error" - and needs to be addressed. Despite this advice you may ignore them. We are in the process of addressing them and will provide an update to the design files.

There are 2 types of vias used in the pcb design. They differ in size to differentiate one type from the other. We asked JLCPCB about this before submitting the design because their order input only allows you to specify one type of via. 

The solution to this is to annotate the order in the PCB remarks field with something like this: "0.3mm via holes are standard through-hole vias, namely: "Via Covering" Tented.
The 11 vias with 0.35mm holes are the via-in-pad ones, namely: "Via Covering" Epoxy Filled & Capped".

You also should select the option: "Confirm Production file" - as this puts the information in front of a real person for review.

We have chosen to fabricate a .6mm, .8mm and 1mm wide boards rather than the standard 1.6mm thick board because the board is tiny and does not need the additional rigidity and it marginally lowers the center of gravity. Be careful if you intend to depanel the boards yourself. It's possible if the board is very narrow that it might break.  

You might also want to "panelize" the boards you order so that they are manufactured as a single large matrix of boards, rather than a single board per substrate. Select the panel option on the ordering page: ![panel option on the order](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/panelize_jlcpcb.png).

If you choose to have JLCPCB to panelize them you'll need to separate them along the "V-cut" - they can be broken apart if you're careful and perhaps after running a very sharp (tungsten) knife blade along the cut.

JLCPCB pages 

![Advanced options](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-advanced-options.png)

![Assembly options](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-assembly.png)

![High spec options](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-high-spec-options.png)

![PCB Specifications](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-pcb-specifications.png)

![PCB Type](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-pcb-type.png)

![Size Requirement](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-size-requirement.png)
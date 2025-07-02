You'll find the complete set of KiCad 9 files for the Remora1 design in the [directory AART11](https://github.com/adrianblakey/slot-car-ecom/tree/main/AART11). We chose KiCad because it's freely available and there's plenty of information to describe how to use it.

You can modify the design and create your own variation. If you choose to do that we'd like to know about it. Alternatively, if you have issues with the design please file an issue on github and we'll try to address it for you.

It's simple to send this automated design to the JLCPCB to get the boards manufactured. Everything you need to do that is in the "production" directory. This directory is output by the KiCad ["Fabrication Toolkit"](https://github.com/bennymeg/Fabrication-Toolkit) plugin that can be added to your KiCad install. 

The directory contains three files which are needed by JLCPCB (or any fabricator) to make the boards, namely:

  - [AART11.zip](https://github.com/adrianblakey/slot-car-ecom/blob/main/AART11/production/AART11.zip) - the Gerber file to make the board  
  - [bom.csv](https://github.com/adrianblakey/slot-car-ecom/blob/main/AART11/production/bom.csv) - bill of materials (parts list)    
  - [positions.csv](https://github.com/adrianblakey/slot-car-ecom/blob/main/AART11/production/positions.csv) - where to place the parts  

The process to generate the files in "production" was as follows: 

  - Download and install KiCad on a computer.   
  - Open the software and use the plugin installer to install "Fabrication Toolkit".  
  - Use git to clone the slot-car-ecom git repo.  
  - Navigate to the KiCad files.  
  - Click on the project file to open them in KiCad. 
  - Open the pcb editor.
  - Use the Fabrication Toolkit icon to generate the Gerber, bill of materials (bom) and placement files.
  - Verify the csv files are created according to [JLCPCB's requirements](https://jlcpcb.com/help/article/bill-of-materials-for-pcb-assembly) and edit accordingly using a spreadsheet program.  
  - Use KiCad to open the Gerbers file and check the output.

Note: There are a couple of defects in this plugin that incorrectly swaps the columns around in the placement and bom files. The corrected files are checked in to repo. in the "production" directory. Note: this defect might be a result of not setting up the plugin correctly - if you know how to fix it - submit a defect and tell us how.

There are 2 types of vias used in the pcb design. They differ in size to differentiate one type from the other. We asked JLCPCB about this before submitting the design because their order input only allows you to specify one type of via. 

The solution to this is to annotate the order in the PCB remarks field with something like this: "0.3mm via holes are standard through-hole vias, namely: "Via Covering" Tented.
The 11 vias with 0.35mm holes are the via-in-pad ones, namely: "Via Covering" Epoxy Filled & Capped".

You also should select the option: "Confirm Production file" - as this puts the information in front of a real person for review.

We have chosen to fabricate a .6mm, .8mm and 1mm wide boards rather than the standard 1.6mm thick board because the board is tiny and does not need the additional rigidity and it marginally lowers the center of gravity. Be careful if you intend to depanel the boards yourself. It's possible if the board is very narrow that it might break.  

You might also want to "panelize" the boards you order so that they are manufactured as a single large matrix of boards, rather than a single board per substrate. Select the panel option on the ordering page: ![panel option on the order](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/panelize_jlcpcb.png).

If you choose to have JLCPCB to panelize them you'll need to separate them along the "V-cut" - they can be broken apart if you're careful and perhaps after running a very sharp (tungsten) knife blade along the cut.

# JLCPCB Ordering Process

  1. Clone the git repo. onto you computer. Or just use the github UI to download copies of the Gerbers/bom/placement files.  
  1. Use a browser to open the [JLCPCB order page](https://cart.jlcpcb.com/quote?spm=Jlcpcb.Homepage.1006)  
  1. Upload the Gerbers file from your computer by clicking on "^ Add Gerber file". 

![Gerber upload](https://raw.githubusercontent.com/wiki/adrianblakey/slot-car-ecom/images/jlcpcb0.png)

On a successful upload JLCPCB will detect the board dimensions and that it's a 4 layer board. Accept the FR-4 default and enter your order quantity (75 in the example - you might want to start with a very small quantity say 5, and accept most of the defaults the first time you do this to minimize any risk you got it wrong ...) and you'll see something like this -

![Successful upload](https://raw.githubusercontent.com/wiki/adrianblakey/slot-car-ecom/images/jlcpcb1.png)

Edit the PCB specification to suit, and see how the price changes. The default values usually result in the best price. We have noticed that JLCPCB pricing is very dynamic and you might expect to see differences from order to order. So it's a good idea to experiment. You can change these to make large or marginal changes to the cost. In this example we've chosen the option to have JLCPCB supply the boards separated from the panel and a .6mm blue board board with ENIG surface finish (gold) 

![PCB Specification](https://raw.githubusercontent.com/wiki/adrianblakey/slot-car-ecom/images/jlcpcb2.png)

Edit the high specification options.  Higher weight copper will cost more and have the benefit of (very marginal) lower on-board resistances. We've check "confirm production".

![PCB High Specification](https://raw.githubusercontent.com/wiki/adrianblakey/slot-car-ecom/images/jlcpcb3.png)

In here you'll want to annotate the Via options. Note: there is also an option to ask JLCPCB to flash the boards for you too - we are in the process of experimenting with this ... Accept the terms and hit confirm. You are now done with the board.

![Advanced options](https://raw.githubusercontent.com/wiki/adrianblakey/slot-car-ecom/images/jlcpcb4.png)

Now go on to the assembly instructions. **Make sure you check both sides.**

![Assembly options](https://raw.githubusercontent.com/wiki/adrianblakey/slot-car-ecom/images/jlcpcb5.png)

Upload the bom and positions files. If JLCPCB have the parts in stock you'll see something like this. Are parts selections are quite popular and generally this list will always be complete.

If they have a parts shortage that's listed here you'll need to separately order and inventory your own parts supply. Follow the links in JLCPCB to locate and order and buy the missing parts and wait until you have them in your inventory before restarting this order. On the very rare occasion they no longer supply one of our parts you'll need to specify an alternative part - if this is an issue please get in touch with us and we'll help.

![Advanced options](https://raw.githubusercontent.com/wiki/adrianblakey/slot-car-ecom/images/jlcpcb6.png)

Accept and agree and you'll get a confirmation page.

![Advanced options](https://raw.githubusercontent.com/wiki/adrianblakey/slot-car-ecom/images/jlcpcb7.png)

Go through the ordering process and by providing payment details (and any coupon they might have offered you). Play around with the shipping options to optimize the cost of shipping. It's possible to save quite a lot by choosing a slower delivery service.

Note: Be prepared to pay both duty and local taxes (sales tax in the US, VAT in the UK) to the delivery service when the boards arrive. (I want to rant here about these charges - but ...)

Once they arrive you'll need to flash some firmware onto them - unless JLCPCB have done it for you.

<!--
![Advanced options](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-advanced-options.png)

![Assembly options](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-assembly.png)

![High spec options](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-high-spec-options.png)

![PCB Specifications](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-pcb-specifications.png)

![PCB Type](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-pcb-type.png)

![Size Requirement](https://github.com/adrianblakey/slot-car-ecom/blob/main/images/jlcpcb-size-requirement.png)
-->
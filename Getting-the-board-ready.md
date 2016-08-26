# So, how do i get a CANBadger?
First things first, you are going to need to get the CANBadger PCB. 

For this, you will need to do two things:

-Download the [Gerber files](https://github.com/Gutenshit/CANBadger/blob/master/CAN_BadgerV0.2_gerber.zip).

-Send them to a PCB manufacturer.

We recommend two PCB manufacturers that we have tested, are cheap, and offer great quality:

-[OSHPark](https://oshpark.com/) which is great for US.

-[Eurocircuits](http://www.eurocircuits.com/) which is great for Europe

This doesn't mean that there might be better ones out there, but it should help if you aren't familiar with PCB prototyping manufacturers :)

Now, the next step are the components you need to buy:

-1x FQP27P06 MOSFET

-1x LM7805 in TO-223 package

-1x BS170 MOSFET

-1x 1N4004 or 1N4007 diode

-1x 6x6x4.3mm momentary switch, like [this one](http://www.incopia2.com/shop/images/pulsador_onoff.jpg)

-1x RJ-45 pcb female connector, without magnetics or LEDs. Pay special attention to how the pins are set! You can see an example [here.](http://image.ec21.com/image/newflycn/oimg_GC04271980_CA04271981/RJ45_PCB_Connector_Gold-plated_3U-50U.jpg)

-1x 23LC1024-I/SN SPI RAM.

-2x MCP2551-I/SN CAN Transceivers

-1x Mini-USB SMD connector, like [this one.](http://www.sunrom.com/media/content/746/USB-Mini-B-Pinout.gif) You will need to remove the two plastic tips on the bottom.

-1x DC-005 2.1mm power socket

-1x Dual color led (Green/Red) with common cathode.

-2x DB9 male connectors for PCB, like [this one.](http://www.neoembedded.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/d/b/db9_male_right_angle.jpg) 

-1x 0.1uf ceramic capacitor

-1x 0.33uf ceramic capacitor

-1x 2K ohm 1/8w resistor

-2x 4.7K ohm 1/8w resistor

-2x 330R ohm 1/8w resistor

-2x 120R ohm 1/8w resistor

-1x 1K ohm 1/8w resistor

-1x 1.2K ohm 1/8w resistor

-2x TO-220 clip-on heat sinks, similar to [this one.](https://static.rapidonline.com/catalogueimages/Module/M029628P01WL.jpg) 


If you are a developer, you might want to populate the UART, GPIO, ECU_CTRL and CAN headers with pins as well.

Once you have your pcb and all the components, you should follow [this layout](https://github.com/Gutenshit/CANBadger/blob/master/CANBadger%20V0.2%20Board%20Layout.pdf) to know where to place the components on the board.

Remember you will also need an mBed LPC1768, or an LPCXpresso LPC1769 board! The difference between them (besides the price), is that the second one includes a debugger, which is extremely useful if you want to modify the code. Both will perform perfectly though.






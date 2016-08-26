# What do i need to connect the CANBadger?

**First things first, the CANBadger will need either 12V, or connection to the on-board USB (the one next to the RJ-45 connector) to operate. If you don't connect one of those, the CAN transceivers will not be available, and the board will not work.**

Depending on how you want to connect it, you will need to make a wiring harness and/or OBD2 cables.

If you are going to use OBD2, then we would suggest to create a cable with a male OBD2 connector, and another one with a female OBD2 connector. If you are going to hook up directly to buses, or play with ECUs on the bench, then you will also need to create a wiring harness.

All of this is pretty straight forward, as you only need to build all these cables following [this pinout.](https://github.com/Gutenshit/CANBadger/blob/master/DB9%20pinout.jpg) . For the female OBD2 connector, just pay attention to the **pin numbers** (NOT the position!), as they are the same as for the male.


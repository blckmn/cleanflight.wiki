Connecting a FrSky XSR to an FC for SMARTPORT telemetry is a problem, given the inversion and single wire (half duplex) nature of the protocol.

The good news is the new XSR from Frsky is easily modded if you have a steady hand and a fine tip soldering iron.

Here is the side of an XSR that you need to solder a couple of wires to in order to directly connect to the FC.

[IMAGE]

The WHITE arrow (middle pin of an XOR chip, SOT23-5) indicates where a connection must be made to the RX of a spare UART on the FC. The GREEN arrow (SOT23 transistor) needs to connect to the TX of the same UART on the FC. 

[IMAGE]

It is fine soldering required. Here's the tip: make sure you wet the area you plan to solder to with some solder first, e.g. the middle pin of the XOR chip (WHITE arrow), and the pad for the transistor.

The connections are 3.3v so can directly connect to the FC. Once connected set the smart port telemetry up in Beta/Cleanflight configurator for the UART you are using on the FC (in the ports tab in configurator). Save and Reboot.

[IMAGE]

Once done, you can move to your Taranis Tx and select the model you have bound for the XSR receiver. Page through to the Telemetry page, and select "discover new sensors". Power up the FC and the Receiver.

NOTE: The smart port only attempts to connect and run within 5 seconds of the FC powering up. If at anytime the connection to the UART is disrupted the smartport telemetry will not operate until the next power cycle of the FC and Rx.
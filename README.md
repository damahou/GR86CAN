# GR86 CAN Info
Some data about G86 CAN bus. Non-Eyesight, non-Premium, MT, European version.

This version of GR86 has 7 CAN buses attached to a central gateway. Six of them
are active buses, carrying live data. The other bus is passive and only carries
data on request. It is attached to the OBDII (DLC3) connector and devoted to
diagnostics.

Among the six active buses, only one is accessible via and Option Connector
which is difficult to reach.

The best way to read data from all the active buses is by making a bypass at
the network gateway. A diagram is provided in this repository
but the connectors (male and female) are not easy to find. A direct manipulation
of the vehicle's wires is not recommended.

As an alternative (see for example
[timurrrr/ft86](https://github.com/timurrrr/ft86)) is to use the Option
Connector and a bypass at the Active Sound module. In this case, the connectors
are widely available, but only two of the 6 live buses get ready to use.

Keep in mind that every manipulation of the vehicle's CANBus system is risky.
I don't recommend you to do so. 

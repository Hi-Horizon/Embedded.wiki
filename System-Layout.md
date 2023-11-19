# introduction
The onboard systen of the boat contain multiple components and sensors that need to communicate with eachother, a brief expalanation of the structure is detailed on this page.

# Main bus
For components to send data to eachother, we use a main bus where every component can contest this line.
To realize this, we use the [CANbus](https://en.m.wikipedia.org/wiki/CAN_bus).
Running at a baudrate of 125000 b/s
(TODO: fact check this)

A table of messages with their id and structure is listed below:
(TODO: add table)

# MTU
The MTU is a multipurpose microcontroller which is programmable. Its function is to collect data from sensors and components without CANbus connection, log data to an SD and send dataFrames to a WiFi module.

We use an STM32G474RE as microcontroller

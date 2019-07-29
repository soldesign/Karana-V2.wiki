# Hardware

## MCU Platform
For prototyping, the STM Nucleo F401 development board was used. As there is no specific hardware developed yet, the hardware configurations are not meant to be final. Information regarding this can be read from the initialization routines in the source code. The following figure shows the temporary pinout configuration:

![pinout](source/images/Pinout.png)
Source: [https://os.mbed.com/platforms/ST-Nucleo-F401RE/](https://os.mbed.com/platforms/ST-Nucleo-F401RE/)

Please note that the STM's Cube-MX initialization software was used for some peripherals and middleware initialization.  
*  [stm32f401re Technical specification](https://www.st.com/resource/en/datasheet/stm32f401re.pdf)
*  [Nucleo-64 Boards User manual](https://www.st.com/content/ccc/resource/technical/document/user_manual/98/2e/fa/4b/e0/82/43/b7/DM00105823.pdf/files/DM00105823.pdf/jcr:content/translations/en.DM00105823.pdf)  

## IoT
For IoT and time management capabilities, the SIM800L SIM-Card module, connected via UART is used.
*  [SIM800L Hardware Design](https://img.filipeflop.com/files/download/Datasheet_SIM800L.pdf)

## Data buffering
For local data buffering, an SD-Card connected via SPI is used. Any SD card and adapter can be used. SD-HC and MicroSD-HC cards up to 8 GB have been tested.

## Future development
To speed up the development process, the chosen MCU-Platform for development is rather on the expensive side. With some relatively easy optimizations, the code should be able to run on the inexpensive, ubiquitous STM32F103RB MCU.

# Software
The following diagram describes the overall system architecture    
<img src="source/images/arch.png" width="500">  
To ease the multitasking of the system, the FreeRTOS kernel is used for managing threads. There are four threads active at any point in time:
* **SourceIO thread** manages the initialization and data acquisition of the SourceIO modules. 
* **Logging thread** manages the initialization of the data buffering subsystem and continuously stores any new
data created by the SourceIO thread
* **Control thread** manages the control funtions of the SourceIO modules
* **Net thread** manages the time and other IoT functionalities, like publishing the buffered data to the InfluxDB

## SrcIOMod modules and module tools
The whole data-logging concept is built around a clearly defined abstract class, the SrcIOMod class. It is meant to represent an entity that provides information that needs to be logged and, optionally a handler to control it.  
<img src="source/images/SrcIO.png" width="600">   

The user is free to define his own modules, as long as they inherit the SrcIOMod class, as shown in the diagram above (the SrcIOMod_modbus is a predefined class). Further inheritance is possible and encouraged. More about process of creating and registering a module is described in the [module implementation tutorial](Creating-a-SourceIOMod-module-implementation).

The *module tools* are building blocks that simplify the development of new modules. They should offer basic functionality (communication protocols, analog and frequency measurements and so on) so that the developer doesn't need to interact with the underlying hardware. At this moment, a tool for modbus communication is already available. The scope is to have as many as possible of them.

# Backend
Karana sends the locally buffered data to a InfluxDB database. For more information about setting up InfluxDB, see the [InfluxDB documentation website](https://docs.influxdata.com/influxdb/v1.7/).

## Future work (sorted by dependency)

Optimizations
*  Improve the communication layer to offer both smaller memory footprint and higher reliability
*  Improve memory usage even further by collapsing more threads together with the use of the FreeRTOS timer feature

Porting
*  Port the project to the even cheaper STM32F1 series.

Features
*  Extend the base of module tools and predefined SourceIOMod classes
*  Integrate the MQTT protocol to allow remote controlling of the system. It could also allow to send the data in binary form, lowering the traffic size.
*  Power savings when idling
*  Implement a software + hardware watchdog

Others
*  Disconnect the project from CubeMX for a cleaner structure
*  Allow for modules to be bundled (composite pattern)
*  Rename some identifiers and improve the debugging messages for easier development
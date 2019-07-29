# Software and hardare configuration
## System configurations

A few runtime constants can be configured in the file *karana_conf.h*. See the file for more information.

## Dynamic system configurations

Karana supports dynamically loading of configuration parameters from a configuration file on the SD Card. At this moment, the only dynamic configuration available is the APN of the SIM card.

### How to create a system configuration file

1.  In the root of the SD Card, create a file named `conf.kcf`
2.  Insert a configuration pair on each line. A configuration pair is a line with the following structure: `<configuration tag>=<configuration string>`, where:
    *   `<configuration tag>` is the identifier of the parameter to be configured. 
    *   `<configuration string>` is the value for the parameter to be configured. 

For example, for setting up the APN, the configuration tag is `SIM_APN` and the configuration string may be `web.vodafone.de`, in case a german Vodafone SIM card is used.
### Configuration file example
This are the contents of a configuration file meant to set up the APN for german Vodafone SIM cards: 

```
SIM_APN=web.vodafone.de
```

## SIM-Card configurations

Besides setting the correct APN (access point) in the *karana_conf.h* file (or in the configuration file), the SIM card **must have the PIN authentication disabled**. 

## SD-Card configuration

Karana runs with most micro-SD HC cards. Cards up to 8GB have been tested.  
The card has to be formatted to FAT32. exFat is not supported. In the root of the card, an empty folder named *DATA* has to be created.  

**IMPORTANT** Every time a  SourceIO module instace is changed or removed, the *DATA* folder must be cleared. The reason is that every logged entry on the SD-Card consists of raw data and the ID of the SourceIO module instace where it originates from. The way the Firmware interprets an entry is by associating it with the SourceIO module instance with the same ID, so consistency must be guaranteed.

## Hardare modules configurations

For hardware configurations of the hardware modules (SIM800L, Card reader etc.), refer to their manufacturer datasheets. For pinouts on the STM32 side, see the hardware initialization files in the project (*gpio.c, spi.c, usart.c, adc.c* etc.).


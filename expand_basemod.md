# Expanding a SourceIOMod module

This section is meant to provide an idea about how an extensive set of *base modules* can simplify the use of Karana. If the reader is not already familiar with the creation of SourceIOModules, reading this [tutorial](Creating-a-SourceIOMod-module-implementation) first is recommended.

## Example: Inheritance of the SourceIOMod_mbus module

Let's say the user wants to use the Karana to monitor a power generator modbus device named `gen`, and trigger an alarm on the device `alarm` if the temperature of the generator exceeds some predefined value. Then she can proceed by firstly defining the two module classes:

```c
typedef struct SourceIOMod_gen SourceIOMod_gen;
typedef struct SourceIOMod_alarm SourceIOMod_alarm;

struct SourceIOMod_gen {
    SourceIOMod_mbus _super;
    int temperature;
};

struct SourceIOMod_alarm {
    SourceIOMod_mbus _super;
    SourceIOMod_gen *gen_p;
};

extern SRCIO_R SourceIOMod_gen_construct(
    SourceIOMod_gen *_this,         // pointer to self
    uint8_t slave_addr);            // slave address of the generator

extern SRCIO_R SourceIOMod_alarm_construct(
    SourceIOMod_alarm *_this,       // pointer to self
    const SourceIOMod_gen *gen_p,   // pointer to the generator instance to monitor
    uint8_t slave_addr);            // slave address of the alarm

```

Now the implemetation of the classes:

```c
// The update function of the generator has to be slightly changed

```
The creation of a SourceIOMod module subclass usually requires the following main steps:
1.  Writing a module tool (if the ones already available do not suffice)
2.  Creating the SourceIOMod module sublcass implementation
3.  Registering the module

# Writing a module tool
This step is only required if the functionality required is not already available trough a [module tool](System-Architecture).  

At the moment this documentation was written, the only already-implemented module tool is the modbus UART. For other capabilities, the user has to implement first the interfacing with the peripherals (analog pins, digital pins, SPI, I2C and so on). This is the only part where the user has to interface directly with the device, and prior knowledge about underlying device and drivers is required. The following links may be useful:

*  [stm32f401re Technical specification](https://www.st.com/resource/en/datasheet/stm32f401re.pdf)
*  [stm32f401re Reference manual](https://www.st.com/content/ccc/resource/technical/document/reference_manual/5d/b1/ef/b2/a1/66/40/80/DM00096844.pdf/files/DM00096844.pdf/jcr:content/translations/en.DM00096844.pdf)
*  [Description of STM32F4 HAL and LL drivers ](https://www.st.com/content/ccc/resource/technical/document/user_manual/2f/71/ba/b8/75/54/47/cf/DM00105879.pdf/files/DM00105879.pdf/jcr:content/translations/en.DM00105879.pdf)
*  [CMSIS-RTOS API](http://www.keil.com/pack/doc/CMSIS/RTOS/html/index.html)

Referring to the SourceIOMod_modbus module, two substeps were required:
1.  Creating the driver for UART1 (initialization, read and write routines)
2.  Writing the modbus library and binding it to the UART1 driver

# Creating the SourceIOMod module sublcass implementation
This step doesn't require any special knowledge about the rest of the system. Still, a degree of OOP (object oriented programming) knowledge is required. As the C language doesn't feature OOP syntax, these features have to be manually implemented. [This lecture](https://www.state-machine.com/doc/AN_OOP_in_C.pdf) should provide the user with all the knowledge needed. In any case, it is **strongly recommended** to read the chapter about [OOP concepts in C](oop_in_c) before going any further.


## The SourceIOMod abstract class
This abstract class is the super class of all the user defined modules. It provides both real and abstract methods for manipulating the modules. There is also a strong coupling between the class and the InfluxDB data structures, as detailed below. For an introduction in InfluxDB data structures terminology, [see this link](https://docs.influxdata.com/influxdb/v1.7/concepts/key_concepts/#measurement).  
Let's have a look at the *SourceIOMod.h* header file, starting with the SourceIOMod abstract class:

```c
struct SourceIOMod {
	/*
	 * Pointer to a Virtual Method Table structure. This holds
	 * function pointers to the methods a inheriting class implements.
	 * Per default, this structure is initialized to empty functions.
	 */
	const SourceIOMod_VMT *vmt;
	/*
	 * This lock can be used to ensure atomic accesses on the structure.
	 * All predefined functions that operate on this class use this lock,
	 * so atomicity is guaranteed, as long as the inheriting class also
	 * uses this lock.
	 */
	const osMutexDef_t os_mutex_def_lock;
	osMutexId lock;
	/*
	 * Pointer to the list of data components.
	 */
	data_comp * comp_list;
	/*
	 * Number of data components
	 */
	uint8_t comp_cnt;
	/*
	 * ID of the instance. Every instance of this class is required to
	 * have an unique ID
	 */
	uint8_t ID;
	/*
	 * Size of the raw, packed data contained by the data components.
	 */
	uint8_t data_raw_size;
	/*
	 * The current state of the instance
	 */
	volatile SRCIO_R state;
	/*
	 * Timers that ensure the update, logging, and controlling of a instance
	 * are done on a regular, periodic basis.
	 */
	tout_t update_period;
	tout_t log_period;
	tout_t ctrl_period;
	/*
	 * A label for the instance (InfluxDB: measurement). Keep it short!
	 */
	const char *label;
};
```
` const SourceIOMod_VMT *vmt ` This is a pointer to the virtual method table. This structure holds pointers to methods that the SourceIOMod class supports and may be overridden. There are currently only two methods that may be overridden.
```c
struct  SourceIOMod_VMT {
	/*
	 * This method updates the values of the module instance by performing
	 * the specific measurements
	 */
	SRCIO_R (*_SourceIOMod_update)(SourceIOMod *_this);
	/*
	 * This method performs control actions on the respective module instance
	 */
	SRCIO_R (*_SourceIOMod_ctrl)(SourceIOMod *_this);
};
```
` const osMutexDef_t os_mutex_def_lock; osMutexId lock;` Used to grant thread exclusive access to a module instance. More on this later.

` data_comp * comp_list` Pointer to an array with the data components of the module. A data component is a container for a specific datatype. All the data that needs to be logged has to be stored by the user in the components  list. We'll get back to it in a moment. 

` volatile SRCIO_R state;` This is the state of an instance. The user implementation has to set this at runtime accordingly.

` const char *label;` A label to identify the instance. This label represents in influxDB terms a *measurement*, which is a container in the database. Basically, a SourceIOMod module instance corresponds to a *measurement* in the database. You may have more modules with the same label/*measurement*.  

Going back, as promised, to the `data_comp` structure: it is the smallest information container, and it corresponds to a *field key/value pair* in InfluxDB.

```c
/*
 * A component container
 */
typedef struct {
	union component {
		uint16_t	comp_u16;
		int16_t		comp_i16;
		uint32_t 	comp_u32;
		int32_t		comp_i32;
	} 	comp __attribute__ ((aligned (4))); // ensure atomic accesses

	const char*     label;		// label (InfluxDB: field key). Keep it as short as possible!
	data_type 	comp_dtype; 	// data type of the component

} data_comp;
```
The `comp` union stores the actual data and is a *field value* in Influx-DB terms. As seen above, a component can be of four types: signed/unsigned 16/32 bit integer. The `data_type` variable indicates which one of them, as enumerated below:
```c
// each component  has a type
typedef enum {
	DTYPE_U16,
	DTYPE_I16,
	DTYPE_U32,
	DTYPE_I32,
	DTYPE_ENUMSIZE
} data_type;
```
The `label` is a string constant that identifies the component, which is in Influx-DB terms a *field key.* If you choose to have more SourceIOMod instances with the same label (alas part of the same *measurement*), then the component labels have to be unique across these instances, otherwise there's no way telling them apart once they're in the InfluxDB database.


The initialization of an instance is done by calling the construct function
```c 
extern SRCIO_R SourceIOMod_construct(
		SourceIOMod * _this,
		const SourceIOMod_init_t *init_stct);
```
where `_this` is a pointer to the instance that has to be initialized, `init_stct` is a pointer to the initialization structure, which is self explanatory:
```c
struct SourceIOMod_init_t {
	uint8_t ID;			// Unique ID of the instance
	data_comp * comp_list;		// Pointer to the components array
	uint8_t comp_cnt;		// # of components in the array

	/*
	 * How often, in ms...
	 */
	uint32_t update_period_ms;  // the values update function should be called
	uint32_t log_period_ms;	    // the values should be logged on the storage device 
	uint32_t ctrl_period_ms;    // the control function should be called
	
	const char *label;          // a label for the instance. Keep it short!
};
```

**Hint:** As you may have already seen in the code comments, it is strongly recommended to keep all labels, especially the component labels (*field keys*), as short as possible. The reason is, for every data point that is sent to the InfluxDB, all the labels are present in the HTTP query. Long labels will unnecessarily bloat the data traffic!

The following functions cannot be overridden and provide further functionality for the user:
```c
extern SRCIO_R SourceIOMod_lock_acq(SourceIOMod *_this)
extern void SourceIOMod_lock_rel(SourceIOMod *_this);
``` 
This two functions allow the user to lock/unlock an instance and gain atomicity in the current thread. As there are three concurrent threads accessing the modules, this may lead to inconsistent data across components. The data accesses inside each component are, no matter what, architecturally atomic.
**Warning**: Locking the instance for too long may lead to unexpected behavior. If, for example, a module's update function waits for IO while having the lock, this may lead to very long waiting times - anywhere longer than 1 ms is considered high. It is recommended to buffer the data first, and then acquire the lock only for the time required to copy the data in the components.

## Example of implementation
Let's look again at the SourceIOMod_modbus module.  
This is the specialization class structure:
```c
typedef struct {
	SourceIOMod _super;			// This has to be the first !!!
	modbusInstanceStruct minstance;         // modbus instance for the modbus library
	const uint16_t *iregs;			// list of input registers addresses
	const uint16_t *hregs;			// list of holding registers addresses
	uint8_t iregs_cnt;			// number of input registers
	uint8_t hregs_cnt;			// number of holding registers

} SourceIOMod_mbus;
```
**IMPORTANT** As seen above, an inheriting module has to contain within itself the module that it inherits. It is very important that it is listed as the **first** variable in the struct. This ensures that a pointer remains valid after is casted, that is, the memory address where the inheriting class instance starts is also the address where the inherited class instance starts. The user can add afterwards variables as needed.   
The next structure is the initialization structure, which is, again, quite self explanatory:

```c
/*
 * Used for construction of the class.
 * Can be discarded after construction.
 */
typedef struct {
	uint8_t mbaddr;			// slave address of the modbus device
	const char ** label_list;	// list of the labels for both input and holding registers (input first)
	const uint16_t *iregs;		// list of input registers addresses
	const uint16_t *hregs;		// list of holding registers addresses
	uint8_t iregs_cnt;		// number of input registers
	uint8_t hregs_cnt;		// number of holding registers
	uint32_t update_per_ms;		
	uint32_t log_per_ms;
	uint32_t ctrl_per_ms;
	const char *label;

} SourceIOMod_mbus_initStruct;
```
The next function is the initialization function for the SourceIOMod_modbus class, found in *SourceIOMod_modbus.c*:

```c
SRCIO_R SourceIOMod_mbus_construct(SourceIOMod_mbus * _this, const SourceIOMod_mbus_initStruct *initstr)
{

	SourceIOMod_init_t srciom_init; // init struct for the SourceIOMod abstract class

	/*
	 * Calculate the number of components and allocate the memory required.
	 */
	srciom_init.comp_cnt = initstr->iregs_cnt + initstr->hregs_cnt;
	srciom_init.comp_list = pvPortMalloc(srciom_init.comp_cnt * sizeof(data_comp));
	srciom_init.label = initstr->label;

	if (srciom_init.comp_list == NULL)
		return SRCIO_MEM;
	/*
	 * Set all components to unsigned short and update their labels. This step is important,
	 * because the construct function of the super class also calculates the raw size of
	 * the data.
	 */
	for (unsigned i = 0; i < srciom_init.comp_cnt; i++) {
		srciom_init.comp_list[i].comp_dtype = DTYPE_U16;
		srciom_init.comp_list[i].label = initstr->label_list[i];
	}
	/*
	 * Set as ID the modbus address of the device
	 */
	srciom_init.ID = initstr->mbaddr;
	/*
	 * Set the log/update/ctrl periods, in ms
	 */
	srciom_init.log_period_ms = initstr->log_per_ms;
	srciom_init.update_period_ms = initstr->update_per_ms;
	srciom_init.ctrl_period_ms = initstr->ctrl_per_ms;
	/*
	 * Now construct the super class, SourceIOMod, by casting the pointer accordingly.
	 */
	SRCIO_R srciom_r = SourceIOMod_construct((SourceIOMod*)_this, &srciom_init);
	if (srciom_r != SRCIO_OK) return srciom_r;
	/*
	 * Now that the super class is constructed, we can continue with the specialization
	 *
	 * Initialize the modbus library
	 */
	modbus_init();
	/*
	 * Create the new virtual method table
	 */
	static SourceIOMod_VMT const vmt = {
			/*
			 * We created our own implementation of the update function, 
			 * so we point to it in the VMT
			 */
			._SourceIOMod_update = &_SourceIOMod_mbus_update,
			/*
			 * We don't use the control, so we can use the default function
			 */
			._SourceIOMod_ctrl = &_SourceIOMod_ctrl
	};

	_this->_super.vmt = &vmt;	// override the VMT
	_this->iregs = initstr->iregs;
	_this->hregs = initstr->hregs;
	_this->iregs_cnt = initstr->iregs_cnt;
	_this->hregs_cnt = initstr->hregs_cnt;
	_this->minstance.slave_addr = initstr->mbaddr;

	return SRCIO_OK;
}
```
As we can see, the main steps are:
1.  Prepare the initialization struct for the SourceIOMod class and initialize it.
2.  Initialize the underlying libraries and/or peripherals (Some of the peripherals are initialized at system start)
3.  Update the VMT
4.  Do the rest of the initialization

Now let's look at the logging function that overrides the default one in the VMT:

```c
static SRCIO_R _SourceIOMod_mbus_update(SourceIOMod *_this)
{
	/*
	 * Cast to our specific instance
	 */
	SourceIOMod_mbus *__this = (SourceIOMod_mbus*)_this;

	int8_t res = 0;

	/*
	 * Read the input registers from IO
	 */
	res = modbus_readInput_list(__this->iregs, log_buff, __this->iregs_cnt, &__this->minstance);
	if (res != 0) {
		_this->state = SRCIO_MOD_NA;
		return SRCIO_IOERR;
	}

	/*
	 * Store the input in the data components registers. 
	 * Acquire the lock to guarantee atomicity across all the input registers.
	 * Remeber, this is not required if atomicity is not relevant.
	 */
	SourceIOMod_lock_acq(_this);
	for (unsigned i = 0; i < __this->iregs_cnt; i++) {
		_this->comp_list[i].comp.comp_u16 = log_buff[i];
	}
	SourceIOMod_lock_rel(_this);
	
	/*
	 * To the same for holding registers
	 */
	res = modbus_readMHld_list(__this->hregs, log_buff, __this->hregs_cnt, &__this->minstance);
	if (res != 0) {
		_this->state = SRCIO_MOD_NA;
		return SRCIO_IOERR;
	}

	SourceIOMod_lock_acq(_this);
	for (unsigned i = 0; i < __this->hregs_cnt; i++) {
		_this->comp_list[i + __this->iregs_cnt].comp.comp_u16 = log_buff[i];
	}
	SourceIOMod_lock_rel(_this);
	
	_this->state = SRCIO_OK;
	return SRCIO_OK;
}
```
For both input and holding registers, we lock the instance. Note that, in order to keep the critical section as tight as possible, the instance is locked only to write the data from the buffer into the data components.

# Registering the module

Now we reached the last step. All the following actions take place in the file *SourceIO_user.h*.  
First, we have to declare the instance struct:
```c
/* Step 1:
 * Declare here the module instances
 */
static SourceIOMod_mbus mbdev_10;
```
Now we have to register it by inserting a pointer in the array `srcio_mods`. To avoid compiler warnings, a cast to *SourceIOMod* is made:
```c
/*
 * Step 2:
 * Register here the modules declared above, casted as SourceIOMod pointers
 */
SourceIOMod * const srcio_mods[] = {
		(SourceIOMod*)&mbdev_10
};
```
In the `SrcIO_user_init(void)` function, we write now the initialization code:

```c
/*
 * Step 3:
 * Initialize all the module instances here.
 *
 * @ret	SRCIO_OK, if all instances were initializes successfully,
 *  otherwise the error code of the module that failed
 *
 */
SRCIO_R SrcIO_user_init(void)
{
	SRCIO_R srcio_r;
        
        static const uint16_t mbdev_10_ireg_addr[] = {0x10, 0x11};
        static const uint16_t mbdev_10_hreg_addr[] = {0x23};
        static const char *mbdev_10_reg_lab[] = {"i_10", "i_11", "h_23"};
       
        SourceIOMod_mbus_initStruct mbus_initsct; 

	mbus_initsct.mbaddr = 0x10;
	mbus_initsct.iregs = mbdev_10_ireg_addr;
	mbus_initsct.iregs_cnt = 2;
	mbus_initsct.hregs = mbdev_10_hreg_addr;
	mbus_initsct.hregs_cnt = 1;
	mbus_initsct.label_list = mbdev_10_reg_lab;
	mbus_initsct.update_per_ms = 1000;              // update each sec
	mbus_initsct.log_per_ms = 1000;                 // store each sec
	mbus_initsct.ctrl_per_ms = SRCIOM_PERIOD_INFTY; // we don't use control
	mbus_initsct.label = "dev_10";

	srcio_r = SourceIOMod_mbus_construct(&mbdev_10, &mbus_initsct);
        if (srcio_r != SRCIO_OK) return srcio_r;

	return SRCIO_OK;
}
```
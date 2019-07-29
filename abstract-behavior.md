## Abstract behavior
# Startup & runtime behavior
For the threads description and architectural details see [the system architecture page](System-Architecture).  

At system start, the following actions take place:
1.  Low-level hardware initialization
2.  peripheral initialization (partially)
3.  Starting up the FreeRTOS Kernel
4.  The *SourceIO* thread initializes the SrcIOMod modules. The rest of peripheral initialization is done here. Both  *Logging* and *Control* threads are waiting for the initialization to finish successfully. The *Logging* thread also waits for the time to be initialized.
5.  The *Net* thread updates the time. After success, the *Logging* thread can finally start logging. 

At this point, all threads are running. For each calendar hour, the *Logging* thread creates a file named *MMDDHHXX.KVF*, where *MM, DD, HH, XX* stand for the calendar month, day, hour and increment index respectively. The increment index is used to resolve naming conflicts, should the Karana be restarted multiple times during the same calendar hour. Every time the *Logging* thread finishes writing such a file, the *Net* thread jumps in and sends the logged data to the InfluxDB.

# InfluxDB coupling

For detailed information about the coupling between the Karana data structures and the InfluxDB data structures see [the module implementation page.](Creating-a-SourceIOMod-module-implementation)  

 
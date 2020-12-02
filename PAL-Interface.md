The interaction with the hardware and platform resources is abstracted from the core library by the definition of a platform abstraction interface. 

For this RGB LED Lighting Shield the only platform resource that has to be provided is the following:

* **I2C**: I2C interface for communication with the onboard XMC.

The PAL interface is implemented as C++ pure virtual classes.

### I2C PAL API

* init( )
* deinit( )
* setClockFreq( )
* read( )
* write( )      
* writeDMX( )

Find the complete specification for each function of the I2C PAL interface in the [PAL Interface](https://infineon.github.io/hall-switch/d1/d9a/group__hspal.html) Doxygen docs section.

<!-- TODO: Change link to the repository -->


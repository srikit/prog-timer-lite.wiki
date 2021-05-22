### Building the firmware

Following software and hardware components are necessary to compile the programmable timer firmware:

* ST-LINK/V2 USB debugger / programmer.
* 2.54mm 4 pin pogo probe cable / adapter.
* [SDCC (Small Device C Compiler)](http://sdcc.sourceforge.net/) 3.8 or newer version.
* [stm8flash](https://github.com/vdudouyt/stm8flash) utility.

This firmware is developed in a Linux environment, and therefore it is recommended to use a Linux-based system to build the firmware. 

After the installation of the above software components, issue the following commands to compile the firmware:

      cd firmware
      make

After the successful compilation, the `uart-prog-timer.ihx` file may need to generate in the firmware directory.

The compiled firmware files are also available to download at the [release](https://github.com/srikit/prog-timer-lite/releases) section of this project repository.
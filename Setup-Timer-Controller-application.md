The timer module can program using a built-in USB UART module. The application software to program the timer module is available at [github.com/srikit/timer-controller](https://github.com/srikit/timer-controller) repository. 

To start the programming, connect the PC and timer module using a USB data cable and apply 5V DC power to the timer module. To verify the connectivity, issue the `lsusb` command and check the attached device list. Usually, the USB to UART interface appears on this list with vendor ID: `1A86` and product ID: `7523`.

![lsusb listing](images/prog-timer-lsusb-mark.jpg)

The _Timer Controller_ application needs a serial device path to establish the serial connection. Use `dmesg | grep tty` command to obtain this path. Most of the time, the serial device path appears with the `ttyUSB` prefix. (Example: `ttyUSB0`).

After obtaining the above information, start the _Timer Controller_ application and follow the below-mentioned steps to establish the connectivity with the timer controller.

1. Enter the device serial path into the text field at the toolbar and press [_Connect_](https://github.com/srikit/timer-controller/wiki/Timer-Programmer-toolbar) button.
2. After establishing the connection, the application list down all available timer configurations in the main window.
3. In case of communication error, restart the _Timer Controller_ application with superuser privileges.

![Timer Controller application](images/timer-controller-small.jpg)

For programming and synchronization details, refer to the Timer Controller documentation at [github.com/srikit/timer-controller/wiki](https://github.com/srikit/timer-controller/wiki).
Interface type: HID  
Common name: TEMPer2  
TEMPered status: believed to partially work - missing subtype ID  
[USB IDs](USB-IDs): [0C45:7401](./0C45:7401)  
Usable interface number: 1  
Manufacturer string: unknown  
Product string: unknown  
Subtype ID: unknown  
Temperature sensors: 2 (internal + external) [FM75](FM75)  
Humidity sensors: 0

***

This device has one internal and one external temperature sensor, which appear to be [FM75](FM75) or compatible sensor chips.

Most of the code to get this device to work is in place, but since we don't know the subtype ID (or how to fetch it), we end up using the subtype for the [TEMPerV1.2](TEMPerV1.2) instead, which means that we only read the internal sensor and ignore the external one. See its page for details on the problems with getting the subtype ID from the device to know which subtype it is.

I first heard about this subtype on 2012-03-08, when mirkt added a [comment on relevak's blog](http://relavak.wordpress.com/2009/10/17/temper-temperature-sensor-linux-driver/#comment-283), reporting that it works with a slightly modified version of Cray's pcsensor program, and included which offsets it uses.

Support for this device has not been confirmed, but is believed to exist based on the report mentioned above.

***

If you have one of these, and would like to help us gain full support for it, please run these commands on it:

	hid-query /dev/hidraw1 1 0x80 0x33 1
	hid-query /dev/hidraw1 1 0x82 0x77 1
	hid-query /dev/hidraw1 1 0x86 0xff 1

and send me the output.

You may need to adjust /dev/hidraw1 to the path for your device; just use `hid-query -e` to list the connected devices and pick the one that says `0c45:7401 interface 1`.

(Note that you do this at your own risk, just like use of TEMPered is at your own risk; I cannot guarantee that you won't damage anything by running this command - I can only say that I believe it to be safe in most circumstances.)

***

This device is very similar to the [TEMPerV1.2](TEMPerV1.2) device in how it works, it really just adds another sensor.

The internal sensor has its high byte in offset 2 and its low byte in offset 3.

The external sensor has its high byte in offset 4 and its low byte in offset 5.

As of July 2018, the following devices are supported, with the following known issues:

* ObdLink ScanTool LX (preferred) or SX (slow, but works) - These devices are supported, however they do not support high speed / 4X communications, so a full read of a 512kb PCM will take roughly 30 minutes. That's long enough that we advise using a Battery Tender or similar device to ensure that your battery doesn't die. However these devices are inexpensive and readily available. The ScanTool MX is not officially supported, but if you have one please give it a try and let us know if it works. (at pcmhacking.net).

* AVT 852 - These devices are fully supported, and the only drawbacks are the price and the process of acquiring one. They cost about $275 and are only available from the manufacturer, and the manufacturer does not have an online store.

* ObdDiag AllPro - We expected this to be the most popular device because it costs less than $40 shipped, and supports high speed VPW communications (40kb/second, also known as "4X mode"). However, they're now out of production.

    The AllPro does have one shortcoming, though. When the app requests all modules in the vehicle to switch to high speed, the AllPro only receives five or six responses, even though there may be a dozen modules. As a result, the app will sometimes enter high-speed mode enough though one of the devices (we're looking at you, BCM...) refuses the request to switch speeds. With difference devices trying to communicate at different speeds, the read attempt will quickly fail. The app will detect this, and in most cases everything will return to normal after a minute or so.  

    However, once in a while the PCM will need to be rebooted by pulling the fuse. (Merely turning off the ignition will not suffice, because the PCM will still be powered by the battery.)

* Any J2534 device - In theory, any of them should work. We've only tested with the VxDiag GDS2, which is available for about $125 on Amazon. 

You might notice that ELM / ELM 327 devices are not in this list. Unfortunately there are so many low-quality knock-offs that it has become hard to find a good one, so we haven't tested with any. If you find one that works, let us know by filing an issue above. Be sure to indicate exactly who made it, and what model it is, and where you bought it, so that other people will have a good chance of getting exactly the same device.
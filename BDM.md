# Background Debug Mode

What is it? https://en.wikipedia.org/wiki/Background_debug_mode_interface

What hardware do you need? https://www.usbjtag.com/zenshop/index.php?main_page=product_info&cPath=1&products_id=11

## How do you hook it up? 

See this thread: https://pcmhacking.net/forums/viewtopic.php?f=42&t=6215&start=50

Make this jig: https://www.thingiverse.com/thing:3565197

See this page for wiring details: http://www.usbjtag.com/jtagnt/ecu411/index.php

You will need pogo pins. I used these: https://www.amazon.com/gp/product/B07HC5VKVT/

Those are no longer available, but pogo pins in general are not hard to find, and the size isn't critical.

## How do you use it?

Read this first: https://www.usbjtag.com/jtagnt/usbjtagnt.pdf

1. Solder to the board, or attach the fixture with the UsbJtag to the board.
1. Plug the UsbJtag device into your computer.
1. Apply 12v power to the board.
1. Register/activate the UsbJtag device. Sorry for the lack of detail here, I did it months ago.
1. Click the settings button (gear and wrench icon) and pick Category:ECU, Protocol:BDM, Target:ECU411 (P01) or ECU4111M (P59)
1. Click the ID button in the UsbJtag app. If you see no response, or if you see "Report these values http://www.usbjtag.com/phpbb3 0000h,0000h" then you've soldered to the wrong places or not all of your pogo pins are touching the circuit board.
1. Click the read, write, or verify buttons as appropriate.

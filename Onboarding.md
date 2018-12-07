# So you want to contribute

Open source projects should have an "onboarding" document that helps contributors-to-be get familiar with the project and the context around the project. Unfortunately, this is ours, and it is admittedly terrible. Please bear with us. This stuff is complex and poorly documented and it's going to take a lot of time and effort to change that.

So far, all we have is this list of things you might want to know, in approximately random order.

### What's the CPU inside the PCM?

The PCM has a Motorola 68332 CPU, which is a derivative of the 68030, which is a derivative of the 68000. If you're well versed in computer history (or just old) you might recognize this as the same family as the early Macs, the Sega Genesis gaming console, and maybe the Commodore Amiga.

But the CPU details only matter if you want to write code for it and you're stuck with assembly... which is traditionally how it's done in projects like this one. Antus wrote the reading kernel in asm, and another collaborator (not sure he wants to be named yet) is working on a writing kernel in asm. In between we tried to use the write kernel created by Dimented24x7 (which he kindly granted permission to distribute), but it uses a messaging protocol that doesn't work well with ELM-based interface devices.

NSFW is working on C code, so little-or-no assembly will be needed. Hopefully. It's looking like we'll have a working asm kernel soon, so the C thing is starting to look like an art project now... Fun to work on, but not sure if anyone will actually want it.

### How does the app communicate with the PCM?

It uses the VPW version of the J1850 protocol, which is one of the OBD2 family of protocols. See also:
http://www.fastfieros.com/tech/vpw_communication_protocol.htm

### How does the all commmunicate with the OBD2 interface devices?

There are three answers to this...

It supports two devices that use their own slight variations on the ELM protocol, which is a text-based serial protocol. Note that most ELM devices on the market today are not sufficient because they will not support the large messages needed for efficient reading and writing of flash memory.

It supports the AVT-852, which uses a proprietary binary serial protocol. It's quite elegant, but the devices are unfortunately about $250 and the manufacturer doesn't seem very interested in selling to individuals.

It supports J2534, which is a Windows API for OBD2 devices. Tazzi from Envyous Customs wrote the J2534 layer and kindly granted permission to distribute it.

Note that all three of the above are just ways to send and receive J1850 VPW messages. Ultimately all turns into those messages, because that's the only language the PCM speaks.


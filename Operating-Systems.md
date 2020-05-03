# The problem

You can only tune your PCM if you have an operating system that has an XDF.

XDFs are only available for a few operating systems.

# The solution

Change to an operating system that does have an XDF.

For the P01, 12212156 is probably the best supported OS (DBW/DBC, MT/AT). But it doesn't do flex-fuel. This was used in many different vehicles.

For the P01, 12216125 supports flex-fuel, but I don't know whether it supports drive-by-wire throttle bodies, and (more importantly) I have not seen an XDF for it.

For the P59, use 12587603. It supports everything,

The 12212156 and 12587603 operating systems have good XDF support, and both are available in every combination of throttle type (DBW, DBC) and transmission type (6MT, 4L60E, 4L80E). For that reason, these operating systems will probably be the first, and possibly be the only, to get hacks in the future (2-step, flat-foot-shift, boost, etc). 

However 12216125 might end up being a better option than 12212156 if it someone creates an XDF, and if can be used with drive-by-wire vehicles.

If you don't have an XDF for your existing OS, you'll have to tune the new OS from scratch. Or, consider paying someone with HPTuners or EFILive to copy your existing tune into one of the operating systems above.

All P01 PCMs will work for both throttle-by-wire and cable throttles, however that is not the case for all P59 PCMs. All P59 PCMs will work with electronic throttles, however cable throttles require IAC drivers, which are only present in the following:

Model Year | Service Number | Hardware Number
---|---|---
2003 | 12576106 | 12570558 
2004 | 12586243 | 12583659 
2005-2006 | 12589462 | 12589161 
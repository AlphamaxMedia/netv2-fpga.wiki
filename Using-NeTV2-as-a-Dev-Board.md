While NeTv2 comes pre-mounted and configured for use as a video overlay device, it can also be used stand-alone as an FPGA development board. 

The most important caveat for this use case is that the default code and image inverts some of the HDMI pairs on the "overlay" input for use with the custom jumper to the Raspberry Pi. If you want to use the NeTV2 with a regular HDMI cable, you will need to rebuild the firmware with the appropriate inversions noted in the pin section, see:

https://github.com/AlphamaxMedia/netv2-fpga/blob/master/netv2mvp.py#L148



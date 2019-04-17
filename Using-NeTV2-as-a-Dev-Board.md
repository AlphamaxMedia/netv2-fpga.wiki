While NeTv2 comes pre-mounted and configured for use as a video overlay device, it can also be used stand-alone as an FPGA development board. 

# Development Environment
There's a lot of ways you can develop for the bare board. You can use it as a stand-alone board, just booting from SPINOR. You can connect to it over ethernet. You can connect to it via JTAG and UART.

The best supported method by the NeTV2 mainline is connection via JTAG and UART via a Raspberry Pi 3B+. Here are instructions to help get you started on that.

1. Prepare a boot image for your Raspberry Pi 3B+. Acquire a microSD card with at least 8GB of space, and download the images at:
http://bunniefoo.com/netv2/production/

You can either use the image burning tool at https://github.com/AlphamaxMedia/usb-pyromaniac, or you can attempt to layer in the image manually. 

To do so, you'll need to make sure you set up the partition table correctly with fdisk, paying attention to set the disk identifier and partition UUIDs correctly. The Raspberry Pi boot sequence looks for the disk ID/partition ID so if that's not set right, the image will do nothing. Once you've got the partition table set up correctly, you can dd/rsync the images into place (the usb-pyromaniac README contains instructions on how to do this).

2. Attach the Raspberry Pi 3B+ to your NeTV2. Be sure to get the alignment of the pins correctly; when done right, the four mounting holes in the Raspberry Pi should align perfectly with the alignment holes on the NeTV2.

3. Power on the NeTV2. This will also provide power to the Raspberry Pi 3B+. 

4. Connect your Raspberry Pi 3B+ to the network. Once inside, you can follow all the other directions in this wiki on how to update the FPGA and/or connect to the UART. Default password is noted on this wiki page: https://github.com/AlphamaxMedia/netv2-fpga/wiki/Customizing-the-Overlay, and most helpful scripts are found in code/netv2mvp-scripts, with docs at https://github.com/AlphamaxMedia/netv2mvp-scripts

# Important Hardware Differences
The most important caveat for this use case is that the default code and image inverts some of the HDMI pairs on the "overlay" input for use with the custom jumper to the Raspberry Pi. If you want to use the NeTV2 with a regular HDMI cable, you will need to rebuild the firmware with the appropriate inversions noted in the pin section, see:

https://github.com/AlphamaxMedia/netv2-fpga/blob/master/netv2mvp.py#L148

You can also try applying a "testing" version of the firmware that's pre-built to support cabled setups:

```
cd ~/code/netv2-fpga
git pull
git checkout chroma-set
cd testing-images
./testing-fpga.sh cable
```

This should automatically detect your board type and upload the correct firmware to expect an HDMI cable instead of the jumper PCB.

Procedure to update the NeTV2 FPGA to the latest build:

1. Ensure the NeTV2 is connected to the Internet (easiest way is to plug an Ethernet cable to a DHCP-enabled router into the exposed Ethernet port)
2. Plug a USB keyboard and mouse into the NeTV2's USB ports
3. Type 'ctrl-q'
4. Double click the "Update FPGA" icon that appears on the mid-left side of the screen
5. Wait for the update to fetch. The screen should blank for about a minute during the update.

Once the update is completed, an unmodified system will resume the "Magic Mirror" UI automatically.

Command-line users can also ssh into the NeTV2 and run ~/update-fpga.sh as an alternative to the above procedure. 


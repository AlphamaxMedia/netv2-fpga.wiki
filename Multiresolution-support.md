The following command sequence will install an alpha build of Multiresolution support.

**This code is extremely alpha, it will have bugs. **

```
cd ~/code/netv2-fpga
git pull
git checkout multires
cd testing-images
./testing-fpga.sh

pm2 stop netv2-status
cd ~/code/flterm
./flterm --port /dev/ttyS0 --speed 115200
# now inside flterm
json off
720p
json on
# hit control-c to break out of flterm
pm2 start netv2-status
```
The command "720p" will configure the system for 720p operation; the command "1080i" will configure the system for 1080i operation.

Issuing the command "1080p" will restore 1080p operation.

Auto-detection of resolution is not (yet) reliable, and may never be because there's a circular dependency between locking the PLL and being able to accurately measure the frequency, and knowing which PLL range to pick in order to allow locking.


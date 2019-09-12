The following command sequence will install a beta build of Multiresolution support.

```
cd ~/code/netv2-fpga
git pull
git checkout multires
cd testing-images
./testing-fpga.sh
```

The system should now support automatic switching and detection between 720p, 1080i, and 1080p modes.

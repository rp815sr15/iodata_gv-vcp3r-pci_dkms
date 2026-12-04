# gv-vcp3rpci-dkms
I-O DATA GV-VCP3R/PCI Driver Patch

# installation

```
git clone https://github.com/rp815sr15/iodata_gv-vcp3r-pci_dkms.git -b debian-13 --depth=1
cd iodata_gv-vcp3r-pci_dkms
dpkg-deb --build --root-owner-group ~/cx88-vcp3r-dkms_1.0_all
sudo apt install ~/cx88-vcp3r-dkms_1.0_all.deb
```

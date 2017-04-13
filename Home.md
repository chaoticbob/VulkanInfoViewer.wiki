````
Add this to usr/share/X11/xorg.conf.d/20-intel.conf (create it if it doesn't exist)
Section "Device"
   Identifier  "Intel Graphics"
   Driver      "intel"
   Option      "DRI"    "3"
EndSection

sudo apt-get install python-mako bison flex build-essential autoconf libtool libpthread-stubs0-dev x11proto-gl-dev libdrm-dev x11proto-dri2-dev x11proto-dri3-dev x11proto-present-dev libxcb1-dev libxcb-dri3-dev libxcb-present-dev libxcb-sync-dev libxshmfence-dev libx11-dev libxext-dev libxdamage-dev libx11-xcb-dev libxcb-glx0-dev libxcb-dri2-0-dev libexpat1-dev
git clone --recursive git://anongit.freedesktop.org/mesa/mesa -b master
cd mesa
autoreconf -vfi
mkdir build
cd build
../configure --with-dri-drivers=i965 --with-gallium-drivers= --with-sha1= --with-vulkan-drivers=intel
make
sudo make install
sudo cp src/intel/vulkan/intel_icd.x86_64.json /usr/share/vulkan/icd.d
````
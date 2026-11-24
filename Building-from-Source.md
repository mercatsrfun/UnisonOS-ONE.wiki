
<img width="960" height="560" alt="REPO" src="https://github.com/user-attachments/assets/e3a0394c-f7dc-463c-acdb-2d9717effeae" />




## Building UnisonOS ONE from Source

UnisonOS ONE uses postmarketOS's 'pmbootstrap' utility alongside our custom 'pmaports' overlay.

## Specifications required to build 

* linux host machine **OR** Windows 10 OR 11 with WSL2

* Python 3.8

* Git

* Minimum Free space required is ATLEAST 20gb of free space. (To allow apps + Custom animation engines to have some space.)


***


## Build steps

1. **Install 'pmbootstrap'**

> pip install --user pmbootstrap

2. **Clone the UnisonOS ONE repo**

> git clone https://github.com/UnisonOS-ONE/UnisonOS.git

3. **Initialize target device**

>  pmbootstrap init

4. **Select device codename & choose 'plasma-mobile' for Mobile or 'plasma-desktop for PC.**

> pmbootstrap install

> pmbootstrap export


***

## Optional QEMU note 

If you reaaally want to run it virtually first, here are the **minimum specifications**.

**RAM**

1. ATLEAST 8gb of ram on said host machine. (This is to allow QEMU to run on 4gb of ram IF you need QEMU.)

**CPU**

2. Intel Core I5 8th gen **OR** equivalent AMD CPU w/ VT-x / AMD-V & SLAT enabled in BIOS. (this is to run our custom shaders + heavy liquid effects)

**GPU**

3. Intel UHD 620 | AMD Vega 8 | NVIDIA GTX 1050 With the latest drivers. (This is required to run the same custom shaders + HEAVY liquid effects.)

Note for QEMU users;
Native windows QEMU has limited 3D acceleration out of the box (virgl / ANGLE) compared to Linux, to get GPU rendering shaders + liquid effects:

*  **Run QEMU inside WSL2 (Ubuntu / Debian) on windows with "-display gtk, gl=on -device virtio-vga-gl". This passes your GPU straight to Mesa / VirGL inside Linux, giving you full OpenGL ES 3.2 Shaders + Rendering for Plasma Mobile**

* **Natively running QEMU, use WHPX ( -accel whpx ) for CPU speed and enable ANGLE/OpenGL display output ( -display sdl,gl=on ), though complex blur shader rendering MAY stutter compared to using WSL2**


***


## Warning!
* **If you emulate ARM64 ( qemu-system-aarch64 ) on a Windows X86_64 PC, your CPU emulation overhead WILL bottleneck your frame rate no matter how powerful your GPU is, please build an X86_64 QEMU target. I had to figure this the hard way. But if you really want to run an ARM64 QEMU system on an X86_64 PC, i won't stop you.**

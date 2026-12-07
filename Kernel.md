# Kernel

The Kernel (Internally named Checkm8 if you run uname or see source) is the basic core of the system like how it is. it starts first and loads a simple driver built into the kernel for reading the sd card, it executes the `initramfs.uarch` on `/root/boot/` and then initiates the NetworkManager and bluetoothctl services and starts their self tests before now finishing on going to springboard for the main OS

# Serial

The main shell is open access, connecting using a serial terminal on baud `115200` and rebooting allows you to use the main shell. the shell has some commands to use and its very limited, more commands are added in later kernel or OS updates. Serial also allows you to get more hidden information when theres crashes

# Panics or Crashes

There are scenarios where the Kernel can get confused and crash. a few of these bugs or programmed crashes are listed below

***

### Ghost SD Card

Bug Reported on **`12/4/26`**

The crash can be caused by ejecting the SD card mid boot, usually after root gets mounted and before initramfs gets read, when initramfs is getting ready to be read the kernel gets into a wall as ENODEV (errno=19, No such Device) gets returned, since there is no initramfs and the kernel wasnt built to handle ENODEV returns it panics and bluescreens

***

### Dummy initramfs

Bug Reported on **`12/4/26`**

The crash can be caused by using the serial console to remove the initramfs.uarch file and using the touch command to make an empty initramfs.uarch file, when you reboot and initramfs gets executed theres no commands so the system cant boot and bluescreens as a catch.

**_This is not a bug! this is built into the kernel. Initramfs can be restored on KFB_**




# KFB Mode
KFB (Kernel Fast Boot) Mode is the Kernel's internal Diagnostics / Recovery mode, this is only used in dire situations.

### Entering KFB
Hold down the A and C buttons (both buttons on the each edge of the M5 Core) then press the reset button on the side of the Core or use serial to reboot, keep the buttons held down until the normal white boot screen is just a black screen with a progress bar and the kernel icon, release them and wait for the diagnostics to load (Usually very fast), once done you will have your terminal and use serial to restore what ever you want.

_**Note: Bluetoothctl and NetworkManager Services will not be started in KFB mode, you will have to manually start it with a command in a later kernel update**_

For the bluetoothctl and networkmanager information refer to the [Services](https://github.com/ra1n0verflow/uarch-os/wiki/Services) page

# Bitmap Logo
The bitmap logo is the main Kernel's logo that gets displayed on all kernel tasks. This includes the Main Bootup, KFB mode, and during a Boot Failiure (Blue screen).

_Fun Fact: The bitmap logo is the checkra1n logo as the entire OS is inspred by the checkmate (checkm8) IOS exploit, PongoOS and Check4rain. The pongoOS refence is easily noticable on boot up_

The Logo is unfortunately unable to be edited in software, the logo is burned directly into the kernel code and cannot be changed without a full build of the Kernel's BIN file and flashed to the hardware.

Logo can be viewed at `boot/bitmap.cpp` in SRC (coming soon) and rendered with `boot/renderer.cpp` with the RenderBitmap Function. The logo color changes too based on the background
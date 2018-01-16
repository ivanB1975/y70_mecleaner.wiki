# HOW TO FUNCTIONALLY DEACTIVATE THE INTEL MANAGEMENT ENGINE ON A LENOVO Y70-70 LAPTOP (OEM FIRMWARE)
Small guide to show how to functionally deactivate the intel management engine (from now on it will be referred as ME) as well as the white list on the Lenovo laptop Y70-70. This guide could be applied to other laptops but I strongly recommend to look at the available information for the specific hardware.

DISCLAIMER1: THIS SOFTWARE IS PROVIDED BY THE AUTHOR "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

 This document contain links to many external websites that are not affiliated with the author. The Author is not responsible for and has no control over these sites, and links to external sites should not be taken as a recommendation or endorsement of the external site's information, products or services.
 The Author takes no responsibility for any loss or damage suffered as a result of using the linked web sites or as a result of using the information published on this document.

 DISCLAIMER2: The author considers an Intel Management Engine functionally deactivated when the [intelmetool](https://github.com/coreboot/coreboot/tree/master/util/intelmetool) from the [coreboot](https://github.com/coreboot/coreboot) project reports that the Intel ME is broken. This is NOT the SAME as saying that the Intel management engine is removed. The goal of this guide is to use the [me_cleaner](https://github.com/corna/me_cleaner) tool to obtain a functionally broken Intel Me on the Lenovo Y70-70 laptop.

## Useful link to get started

Here a list of links where to find plenty of information about the ME, what is it, how to effectively disable it erasing part of its filesystem's partitions:

* [Intel Management Engine](https://recon.cx/2014/slides/Recon%202014%20Skochinsky.pdf)
* The [coreboot](https://coreboot.org/) project
* The [libreboot](https://libreboot.org/) project
* The [me_cleaner](https://github.com/corna/me_cleaner) project

This guide will not describe the ME, but it will focus only on the pragmatic task of partially eliminate it by using the me_cleaner tool.

## List of tools

Here a list of all the hardware needed for the process:

* 1 Raspberry pi or Banana pro (I used a banana pro)
* 6 Jumper cables female to female
* 1 Pomona SOIC clip for 8 pin chip (other laptops could have a 16 pin chip)
* 1 AC adapter for the banana pro board capable of an output of at least 1.5 A
* 1 screw driver to open the back of the laptop
* 1 additional laptop or desktop to control the banana pro via ssh (optional)
* 1 monitor, mouse, keyboard to connect to the banana pro (optional)

This is all what is needed regarding the hardware. Here a list of the software needed:

* bananian os installed on the banana pro
* UEFITool
* an HEX text editor (any is fine)
* flashrom installed on the banana pro

## Installing Flashrom on the Banana pro

I assume that the reader knows how to connect to the banana pro via ssh using another computer, or in case no other computers are available to use an external monitor, a keyboard and a mouse to be able to interact with the banana pro.

Note that starting from Debian/Raspbian Stretch, flashrom is available in the [repos](https://packages.debian.org/search?keywords=flashrom&searchon=names&suite=all&section=all&sourceid=mozilla-search), so you the command to install it is:

    $ apt-get install flashrom

In case the version of rasbian/bananian is older here the steps to follow.
This [guide](https://github.com/bibanon/Coreboot-ThinkPads/wiki/Hardware-Flashing-with-Raspberry-Pi) can be followed but there are some differences between the hardware of the banana pro and Raspberry pi. Here the commands used to install flashrom on the banana pro:

    $ sudo apt-get install build-essential pciutils usbutils libpci-dev libusb-dev libusb-1.0-0 libusb-1.0-0-dev libftdi1 libftdi-dev zlib1g-dev subversion
    $ svn co https://code.coreboot.org/svn/flashrom/trunk flashrom
    $ cd flashrom
    $ make
    $ sudo modprobe spi_bcm2708 (for the banana pro the command is: sudo modprobe spi_sun7i)
    $ sudo modprobe spidev

The module spi_sun7i is specific for the hardware of the banana pro.
The flashrom program is ready to be used to read and write the BIOS chip.

## Installing the intelmetool on the Lenovo Y70-70

I assume that you are already running a gnu/Linux distribution on the Lenovo Y70-70. The [intelmetool](https://github.com/coreboot/coreboot/tree/master/util/intelmetool) is a software provided by the coreboot project that can show the status of the ME.
It is possible to use it also to assess if the BIOS is protected by the intel bootguard.
The [intel bootguard](https://github.com/corna/me_cleaner/wiki/Intel-Boot-Guard) is explained very well in the github project of the me_cleaner.
To install and patch the intelmetool to be able to detect the intel bootguard here the steps:

    $ git clone --depth=1 http://review.coreboot.org/p/coreboot
    $ cd coreboot/util/intelmetool/

The intelmetool must be compiled with the command:

    $ make (compile it)
    # modprobe msr (load the module)
    # ./intelmetool -b (run the command)

[Here](https://github.com/corna/me_cleaner/wiki/Intel-Boot-Guard) are all the information needed.

## Opening the laptop

To open the laptop can be used a small screwdriver. Once all the screws are removed from the bottom of the laptop, the battery must be disconnected.
The BIOS chip is relatively big and usually has 8 or 16 pins. In this case it is a 8 pin chip. On the diagrams of the laptop it is indicated as chip U4 and it has the following code on it:

    AH1431
    25B64BSIG
    ESH358

## Connecting the banana pro gpio to the pomona clip

First of all [this link](https://github.com/bibanon/Coreboot-ThinkPads/wiki/Hardware-Flashing-with-Raspberry-Pi) gives all the information needed about hardware flashing using a Raspberry pi board. In the specific case of this guide it is used a banana pro board. This board GPIO is exactly the same as that on the Raspberry pi one. Only 6 pin are used on the pomona clip and so only 6 jumper cable female to female are used.

Here the diagram of the GPIO of the banana pro board as it can be download from the manufacturer website.

![Banana_Pro_GPIO](http://wiki.lemaker.org/images/a/a3/Banana_Pro_CON6_Definetion.png)

The flash chip on the lenovo Y70-70 is an 8 pin chip and the schematics are the same as in this picture:

![Flash_chip](https://www.ghostlyhaks.com/forum/attachment/288)

Note that the first pin is indicated with a dot and on the BIOS chip as well a dot identifies the first pin.

Here the connection from the pomona clip (the number on the left) and the gpio of the banana pro (the number between parenthesis on the right)

<table border="1">
 <tr>
   <th>1 (24)</th>
   <th>8 (17)</th>
 </tr>
 <tr>
   <td>2 (21)</td>
   <td>7</td>
 </tr>
 <tr>
   <td>3</td>
   <td>6 (23)</td>
 </tr>
 <tr>
   <td>4 (25)</td>
   <td>5 (19)</td>
 </tr>
</table>

Only 6 pins are used and the pin 3 and pin 7 are unused.
The pin number 1 of the flash chip is indicated on the chip with one small visible dot. To be able to safely remove and replace the clip from the chip several times a small dot was drawn on the clip with a permanent marker.

Here how it appears the pomona clip attached to the BIOS chip and connected to the banana pro. It is important that the battery connector is disconnected from the motherboard.

![pomona_banana](https://trisquel.info/files/flash.jpg)

## Dumping the old BIOS

Once the pomona clip is installed on the chip the banana pro can be switched on. I will describe the commands run from a ssh session to the banana pro from another laptop.

Using the flashrom program and following this excellent [guide](https://github.com/corna/me_cleaner/wiki/External-flashing):

    $ flashrom -p linux_spi:dev=/dev/spidev0.0 -r original_dump.rom

This command reads the BIOS chip and dump the content on a file. This file is extremely important since it can be used to restore the old BIOS in case something goes wrong with the writing of the modified bios. It must be copied on a safe place and as well on the machine where the me_cleaner is present.

## Using the me_cleaner tool to partially remove the ME

The [me_cleaner](https://github.com/corna/me_cleaner) is a python script so it doesn't require any installation except to have a working python executable where it is run.
Using the [me_cleaner guide](https://github.com/corna/me_cleaner/wiki/External-flashing) run this command:

    $ python me_cleaner.py -O modified_image.rom original_dump.rom


## Flashing the modified image

The modified image of the BIOS can be copied to the banana pro and flashed to the BIOS chip with this command:

    $ sudo ./flashrom -p linux_spi:dev=/dev/spidev0.0 -w modified_image.rom
    flashrom v0.9.9-r1954 on Linux 3.4.111-bananian (armv7l)
    flashrom is free software, get the source code at https://flashrom.org

    Calibrating delay loop... OK.
    Found GigaDevice flash chip "GD25Q64(B)" (8192 kB, SPI) on linux_spi.
    Reading old flash chip contents... done.
    Erasing and writing flash chip... Erase/write done.
    Verifying flash... VERIFIED.

The important line is the VERIFIED one. This ensures that the BIOS was successfully flashed with the new copy of the firmware.
Now the pomona clip can be disconnected, the battery connected back and the laptop rebooted.

## Results: checking if ME is active

To check if the removal of the ME was effective, two different system were used. First the presence of the ME device was searched on the pci devices:

    lspci | egrep '(ME|HECI)'

The empty result is a good test. The final check is using the intelmetool from the coreboot project:

    $ sudo ./intelmetool -s
    MEI was hidden on PCI, now unlocked
    MEI found: [8086:8c3a] 8 Series/C220 Series Chipset Family MEI Controller #1

    ME Status   : 0x1e003052
    ME Status 2 : 0x10322152

    ME: Bringup Loader Failure  : NO
    ME: Firmware Init Complete  : NO
    ME: Manufacturing Mode      : YES
    ME: Boot Options Present    : NO
    ME: Update In Progress      : NO
    ME: Current Working State   : Recovery
    ME: Current Operation State : M0 with UMA
    ME: Current Operation Mode  : Normal
    ME: Error Code              : Image Failure
    ME: Progress Phase          : BUP Phase
    ME: Power Management Event  : Clean Moff->Mx wake
    ME: Progress Phase State    : M0 kernel load

    ME: Extend SHA-256: ####

    ME: has a broken implementation on your board with this BIOS
    ME: failed to become ready
    ME: failed to become ready
    ME: GET FW VERSION message failed
    ME: failed to become ready
    ME: failed to become ready
    ME: GET FWCAPS message failed
    Re-hiding ME device...done

The test shows that the ME boot is stopped at the BUP phase (Bring UP hardware) and that the ME has a broken implementation. The Operation mode is normal and in fact the system is stable and doesn't switch off after 30 minutes. The ME is functionally disabled on the Y70-70.

## Improvements for the OEM Lenovo Bios

Since the original BIOS is untouched I created an additional page that describes how to eliminate the white list from the bios and how to change the BIOS logo visible at boot. Here the [page](https://github.com/ivanB1975/y70_mecleaner/wiki/Improvements-for-the-Lenovo-OEM-bios).

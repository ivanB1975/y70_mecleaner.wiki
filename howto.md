# HOW TO FUNCTIONALLY DEACTIVATE THE INTEL MANAGEMENT ENGINE ON A LENOVO Y70-70 LAPTOP (OEM FIRMWARE)
Small guide to show how to functionally deactivate the intel management engine (from now on it will be referred as ME) as well as the white list on the Lenovo laptop Y70-70. This guide could be applied to other laptops but I strongly recommend to look at the available information for the specific hardware.

 <font color='red'><b><p>DISCLAIMER1: THIS SOFTWARE IS PROVIDED BY THE AUTHOR "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE..</p>

 <p>This document contain links to many external websites that are not affiliated with the author. The Author is not responsible for and has no control over these sites, and links to external sites should not be taken as a recommendation or endorsement of the external site's information, products or services.
 The Author takes no responsibility for any loss or damage suffered as a result of using the linked web sites or as a result of using the information published on this document.</p>

 <p>DISCLAIMER2: The author considers an Intel Management Engine functionally deactivated when the [intelmetool](https://github.com/coreboot/coreboot/tree/master/util/intelmetool) from the [coreboot](https://github.com/coreboot/coreboot) project reports that the Intel ME is broken. This is NOT the SAME as saying that the Intel management engine is removed. The goal of this guide is to use the [me_cleaner](https://github.com/corna/me_cleaner) tool to obtain a functionally broken Intel Me on the Lenovo Y70-70 laptop.</p></b></font>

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

The intelmetool must be patched with the command:

    $ git fetch https://review.coreboot.org/coreboot refs/changes/28/16328/21 && git cherry-pick FETCH_HEAD

and compiled with:

    $ make (compile it)
    # modprobe msr (load the module)
    # ./intelmetool -b (run the command)

After assessing that the intel bootguard is not a problem the intelmetool can be de-patched and recompiled. [Here](https://github.com/corna/me_cleaner/wiki/Intel-Boot-Guard) are all the information needed.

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

## Disabling the white list from the BIOS

The Lenovo Y70-70 BIOS has a white list that doesn't allow the use of hardware that is not approved by Lenovo. This together with the ME is an obstacle to the use of free software on the laptop since the wifi card approved require proprietary firmware. To be able to install wifi cards compatible with free gnu/Linux distribution the whitelist must be eliminated.
Following [this guide](https://www.tonymacx86.com/threads/guide-lenovo-g50-70-and-z50-70-bios-whitelist-removal.187340/), the white list was eliminated.
First of all it is necessary to install [UEFITool](https://github.com/LongSoft/UEFITool). To do that the repository can be cloned or downloaded and compiled:

    $ sudo apt-get install libxtst-dev build-essential libqt4-dev qt4-qmake
    $ qmake
    $ make

Here the list of steps to eliminate the whitelist:

1. Taking the last rom image with the modified ME region
2. Using the [UEFITool](https://github.com/LongSoft/UEFITool) load the image
3. Go to the [guide](https://www.tonymacx86.com/threads/guide-lenovo-g50-70-and-z50-70-bios-whitelist-removal.187340/) and note the hex code of the region surrounding the value 74, it represents a conditional jump instruction in assembly:
In this case the 74 values and region to look for are 3:
    - 00 00 74 20 83 3D
    - 00 00 74 40 48 83
    - 84 DB 74 10 C7 44
4. Search the HEX pattern of the first region with UEFITool. It will find this:

    Hex pattern "00007420833D" found as "00007420833D" in PE32 image section at header-offset 2FBh
5. Double click on it and it will show a PE32 image section
6. Right click and extract as is, saving the file as pe32_section.sct
7. Now it is time to use an HEX editor.
8. Open the file pe32_section.sct on the HEX editor and search for the first pattern. it is important that the editor is in overwrite mode.
9. It will find it and the value 74 is in a different offset respect the guide since this is a different bios. Overwrite the value 74 with the value EB
10. Do the same for the other two regions
11. Save the file
12. Go back in UEFITool and right click on the same PE32 image section and choose replace as is. Select the file saved before with the new values.
13. Under the file menu choose save image file and choose a different name than the original file. This will trigger the re-packing of the bios rom with the updated section.
14. Use the new rom to flash the bios.

And this should have removed the whitelist from the BIOS.

## CHANGING THE BIOS LOGO

Looking at a [tutorial]( https://www.bios-mods.com/forum/Thread-Extracting-boot-logo-other-stuff-from-a-UEFI-Tiano-Insyde-FD-image) on how to modify the BIOS boot logo, I used the following steps:

1. Search with UEFITool the GUID in the latest modified BIOS image: 6F0CF054-AE6A-418C-A7CE-3C7A7CD74EC0

 Found the result GUID pattern "6F0CF054-AE6A-418C-A7CE-3C7A7CD74EC0" as "54F00C6F6AAE8C41A7CE3C7A7CD74EC0" in 

     6F0CF054-AE6A-418C-A7CE-3C7A7CD74EC0 at header-offset 0h

2. After expanding that scrolling to the bottom there are files with subtype "Freeform". In total 9 files.

3. Opening one of them I can access other 2 sublevels:

       0F85BFDB-B54B-4C5E-85E6-6A9419F814F6 File of subtype "Freeform"

           FC1BCDB0-7D31-49AA-936A-A4600D9DD083 Section subtype "GUID defined"

               Raw section Section of subtype "raw"

4. With right click on the raw section and choosing the option "Extract body..." it save a ".raw" file that is a ".tga" file (Truevision Graphics X File).
And the preview show exactly the logo that I want to change. The 9 files show all the same but with different sizes. Probably the same BIOS section is used in many different machine with different panel resolution.
5. The image to modify has a resolution of 768x432
6. The image can be modified using Gimp
7. Once modified the image must be re-added to the BIOS file using the UEFITool and replacing the body with the modified image.
8. The BIOS can be flashed again and this time new logo will appear at boot

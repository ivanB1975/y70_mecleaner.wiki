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

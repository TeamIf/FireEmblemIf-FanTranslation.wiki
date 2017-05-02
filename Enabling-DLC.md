# Enabling Out-of-Region DLC using CFW
If you're using a non-Japanese 3DS with custom firmware (CFW) to play _Fire Emblem If_ and attempt to use DLC (like Invisible Kingdom), you'll likely find that the game completely ignores the new content. Luckily, it's not too difficult to get it working, although the steps differ depending on your CFW setup.

**This guide assumes you have already installed the DLC on your device. We can't help you obtain them. This also assumes you're on CFW; if you're using HANS, this guide isn't for you.**

## Using Luma3DS
If you have Luma3DS, its region emulation feature makes the process incredibly simple.

1. With the 3Ds powered off, press and hold Select, then press the power button. Keep Select held until Luma's config menu appears.
2. Check the option **Enable patching**.
3. On your SD card, make a new folder in `luma` and name it `titles`.
4. Inside `titles`, create another folder and name it after the titleid of the base game version you have installed:
  * `000400000012DC00` for Byakuya Oukoku/Hoshido
  * `000400000012DD00` for Anya Oukoku/Nohr
  * `000400000012DE00` for the Special Edition
5. Inside that folder, create a text file named `locale.txt`. Open it up and type `JPN JP`. Save and close.
6. Pop the SD card back into your 3DS and you should now be able to access your installed DLC.

**The above instructions apply to Luma3DS 7.0 and above!** If you're using 6.6 or earlier and cannot update, instead of `\luma\titles\titleid\locale.txt`, use the file structure `\luma\locales\titleid.txt` with "JPN JP" written inside titleid.txt. The option to check in Luma's config menu will be called **Enable region/language emu. and ext. .code**.

## Using NTR CFW

If you're using another firmware, you can get DLC working with an NTR plugin. For more information on what NTR CFW is, [check out this handy guide](https://www.reddit.com/r/3dshacks/comments/4kfqv0/guide_how_to_installuse_ntr_cfw_cheatsreal_time/). Many of the steps mentioned here are discussed there, as well.

1. You'll first want to download one of the releases found [here](https://github.com/44670/BootNTR/releases). In that zip archive, you'll want to extract **BootNTR.cia** and **ntr.bin**. Place ntr.bin in the root folder of your SD card, and BootNTR.cia in a location where you can install it later.
  * If you're on a recent firmware like 11.X, [use this version of BootNTR instead](https://github.com/astronautlevel2/BootNTR/releases/latest). You still need ntr.bin from the first archive, though.
2. Download the NTR language emulation pack [here](http://filetrip.net/dl?ULlztV6hko). We only need **langemu_jp.plg**, so extract it and set it aside for later.
3. On your SD card's root, create a folder called `plugin`, and inside that, create another folder and name it the same as the titleid of the base game version you have installed:
  * `000400000012DD00` for Anya Oukoku/Conquest, `000400000012DC00` for Byakuya Oukoku/Hoshido, and `000400000012DE00` for the Special Edition
4. Place langemu_jp.plg into the folder you just made.
5. Put the SD card back into your 3DS, boot as usual, and use your CIA installer program to install BootNTR.
6. Open BootNTR and let it do its thing. If it doesn't close on its own after it's finished, return to the Home menu.
7. If NTR ran without errors, start Fire Emblem If. If everything is working correctly, you'll see the screen flash green for a second as it loads.
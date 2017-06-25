# Applying the Patch Using the Provided Patcher (Outdated)
**As of June 25, we bundle the patch with a new patching program. The following is for our previous patcher that's bundled with versions 4.1 and below.**

To use the patch, you'll need the following things:

* Python 2.7 should be installed on your PC!
* [ncch_gen.py](https://github.com/ihaveamac/3DS-rom-tools/blob/master/ncchinfo_gen/ncchinfo_gen.py) script file
* A 3DS on custom firmware (CFW) or with Homebrew Launcher, and Decrypt9
* slot0x25KeyX.bin or aeskeydb.bin, both of which we cannot provide
* A legally-obtained physical copy of Fire Emblem If: Anya Okoku/Byakuya Okoku/Special Edition
* A copy of the patch files, downloaded from the appropriate location

## Preparing the Game
Before we can do anything, we need to create a backup of our game. We can do this easily through [Decrypt9](https://github.com/d0k3/Decrypt9WIP/releases/). To dump your game, make sure it's inserted in the 3DS, and with Decrypt9 open, select `Gamecart Dumper Options` and then `Dump Cart (full)`.

Once you've got your .3ds ROM file, you'll need to acquire the Xorpads required to decrypt it before you can run the patcher. **Be sure that you have Python 2.7 installed on your PC before continuing!** Drag and drop your dumped .3ds-file into the same directory you have ncchinfo_gen.py. Open up a command prompt, point it to that directory (for example, `cd c:\Users\User\Folder`), and type `ncchinfo_gen.py Game-Title-Here.3ds`. Now you should find a "ncchinfo.bin" inside the directory, as well.

Copy this file to your SD card into the Decrypt9 working directory (normally "SD:\files9), along with the dumped game and either slot0x25KeyX.bin or aeskeydb.bin. Put your SD card back into your 3DS and start Decrypt9 to create the Xorpads.

## Patching the Game
Once you've dumped your Xorpads, place them in a sub-folder called "Xorpads" with the patcher executable, and then extract the patch zip's contents to the same folder as the executable. Your folder should look something like this:

![](http://i.imgur.com/2Kh4pSn.png)

(BFZJ = Special Edition, BFXJ and BFYJ = Hoshido/Nohr)

The Xorpads you'll need will be named "Main.exheader", "Main.romfs", "Main.exefs_norm", and "Main.exefs_7x". At this point, open the patcher. Select the .3ds rom, the Patch folder, and your Xorpad folder in the appropriate boxes, then hit "Validate Xorpads" and wait for the program to finish the process. At this point, the program should look like this:

![](http://i.imgur.com/wTHKFnZ.png)

If you're going to be playing the game from a Gateway 3DS cartridge, choose whether or not to use CARD 2 and hit the "Build 3DS" button. CARD2 games have easier-to-deal-with save file exporting/importing, but you can't trim them, and FE:If is normally a CARD1 game. I'd recommend CARD2, but it's not the default option. The resulting file will be build to "Whatever_Patched.3DS" in the same directory as your ROM.

If you're playing the game from custom firmware, choose the "Build CIA" button. The patcher will build a .cia copy of the game that you can install with the CIA installer of your choice. Fair warning, this option requires your PC have more than 2GB RAM, and it can cause your PC to lag a lot while it builds the CIA.
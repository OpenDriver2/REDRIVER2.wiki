Страница так же доступна на [русском языке](https://github.com/OpenDriver2/REDRIVER2/wiki/Installation-instructions:RU)  
Cette page est également disponible en [français](https://github.com/OpenDriver2/REDRIVER2/wiki/Installation-instructions:FR)

## Before installation
You need to own a copy of your both Driver 2 CDs to play the game. 

For legal issues, project does not provide Driver 2 CD contents and **you must** obtain it by yourself.

## Game version information
There are two known versions of the game which has little [differences](https://github.com/OpenDriver2/REDRIVER2/wiki/Game-version-differences).

See http://redump.org/discs/quicksearch/driver-2/ for more information

Supported versions:
|CD serials|Region/Language|Description|Build date|Status|
|---|---|---|---|---|
|SLES-02993 / SLES-12993| PAL EU/English | **Initial** rev 1.0 | Oct 12 2000 |Full support
|SLES-02993-P / SLES-12993-P| PAL EU/English | **Platinum** rev 1.1 | Oct 29 2000 |Full support
|SLUS-01161 / SLUS-01318| NTSC US/English | **Initial** rev 1.0| Oct 12 2000 |Full support
|SLUS-01161GH / SLUS-01318GH| NTSC US/English |**Greatest Hits** rev 1.1| Oct 29 2000 |Full support

*Other languages to be supported later*

## New installation method
- Dump both of your **Driver 2** CDs to ISO or BIN/CUE file (use CDMage or UltraISO)
- Your game folder next referred as **<your_redriver2_folder>**
- Download the [latest release](https://github.com/OpenDriver2/REDRIVER2/releases) or [artifact](https://ci.appveyor.com/project/SoapyMan/redriver2-10jm8/branch/master) and extract it to **<your_redriver2_folder>** [(example)](https://i.ibb.co/YpdFLGH/replace.png) [(result)](https://i.ibb.co/ZKwsVfh/result.png)
- Move CD1 and CD2 image files to **<your_redriver2_folder>**/install and rename them as **Driver2CD1.bin** and **Driver2CD2.bin** respectively
- Make sure that **config.ini** section `[cdfs]` points to the right CD1 image file (example: `image=install/Driver2CD1.bin`)
- Install latest Java runtime
- Run **_convert_cd_fmv_xa.bat** and wait until completed
- Run REDRIVER2

## Old installation method
- Dump both of your **Driver 2** CDs to ISO or BIN/CUE file (use CDMage or UltraISO)
- Extract only CD1 game ISO or BIN/CUE to your folder (next referred as **<your_redriver2_folder>**) on hard drive (example: **"D:\Games\Driver 2\"**) [so it will look like this](https://i.ibb.co/jVXCc0C/extract.png)
- If you have a **PAL** version, be sure to rename `DRIVER2/GFX/SPLASH1P.TIM` to `DRIVER2/GFX/SPLASH1N.TIM` (change **P** to **N**)

- (Optional) go to **<your_redriver2_folder>\DRIVER2\FMV** and delete all .STR files (and keep .SBN). Also delete all **<your_redriver2_folder>\DRIVER2\XA** files

- Download the [latest release](https://github.com/OpenDriver2/REDRIVER2/releases) or [artifact](https://ci.appveyor.com/project/SoapyMan/redriver2-10jm8/branch/master) and extract it to **<your_redriver2_folder>** [(example)](https://i.ibb.co/YpdFLGH/replace.png) [(result)](https://i.ibb.co/ZKwsVfh/result.png)

## Installing (Linux)
### Installing from source
Steps are same as Windows except paths and you'll need to install additional libraries as game can be run only on **i386** platform:
- `libsdl2-2.0-0:i386`
- `libopenal:i386`
- `libjpeg-turbo8:i386`
### Installing the flatpak package
Download the flatpak file from [Appveyor](https://ci.appveyor.com/project/SoapyMan/redriver2-10jm8/branch/master) and add the flathub repository and runtimes.  
You can remove the --user to install it system-wide. It requires superuser authorization if you choose the latter.

```
flatpak --user remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak --user install flathub org.freedesktop.Platform/x86_64/20.08 -y
flatpak --user install flathub org.freedesktop.Platform.Compat.i386/x86_64/20.08 -y
flatpak --user install flathub org.freedesktop.Platform.GL32/x86_64/20.08 -y
```

Finally, install the package: `flatpak install io.github.opendriver2.Redriver2.flatpak`  
The Driver 2 game files needs to be put in the following directory: `~/.var/app/io.github.opendriver2.Redriver2/data`

## Retrieving game video and audio
0. Download [jPSXdec](https://github.com/m35/jpsxdec/releases) and install latest Java
1. Run jPSXdec and open your **CD1** ISO or BIN/CUE file
2. change **Directory** to  **<your_redriver2_folder>** on hard drive
3. In bottom of jPSXdec window open dropdown menu and select **All videos** and push **Select...**
4. Repeat previous step but instead select **All audio (excluding video audio)** [(graphic example)](https://i.ibb.co/wwD01fQ/jpsxproc.png)
5. Click **Save All Selected** and check if AVI and WAV files are going to be saved, then hit **Start** [(graphic example)](https://i.ibb.co/PxpzYyy/jpsxproc2.png)
6. Repeat steps 1-5 for **CD2** and it's *done*.

# After you've done all the steps
You also may need MSVC++ Redist 2016-2019 if you haven't already installed:
https://aka.ms/vs/16/release/vc_redist.x86.exe

Simply start **REDRIVER2.exe** (red RED2 icon). If you installed game incorrectly, you will see error messages.

Don't forget to check [control mapping](https://github.com/OpenDriver2/REDRIVER2/wiki/Controls) 

Enjoy the improved Driver 2 PC version without emulation!

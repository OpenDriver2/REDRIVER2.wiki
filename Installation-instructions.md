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

## Installing on Windows (method 1)
0. Dump both of your **Driver 2** CDs to ISO or BIN/CUE file (use CDMage or UltraISO)
1. Your game folder next referred as **<your_redriver2_folder>**
2. Download the [latest release](https://github.com/OpenDriver2/REDRIVER2/releases) or [artifact](https://ci.appveyor.com/project/SoapyMan/redriver2/branch/master) and extract it to **<your_redriver2_folder>**
3. Get the [Launcher](https://github.com/OpenDriver2/Launcher/releases) and place it to **<your_redriver2_folder>**
4. Install latest [Java runtime](https://www.java.com/en/download/)
5. Run Launcher, click "Setup wizard" and chose CD1 and CD2 images and click "Install"
6. Click "Launch game"

## Installing on Windows (method 2)
0. Dump both of your **Driver 2** CDs to ISO or BIN/CUE file (use CDMage or UltraISO)
1. Your game folder next referred as **<your_redriver2_folder>**
2. Download the [latest release](https://github.com/OpenDriver2/REDRIVER2/releases) or [artifact](https://ci.appveyor.com/project/SoapyMan/redriver2/branch/master) and extract it to **<your_redriver2_folder>**
3. Move CD1 and CD2 image files to **<your_redriver2_folder>**/install and rename them as **Driver2CD1.bin** and **Driver2CD2.bin** respectively
4. Make sure that **config.ini** section `[cdfs]` points to the right CD1 image file (example: `image=install/Driver2CD1.bin`)
5. Install latest Java runtime
6. Run **_convert_cd_fmv_xa.bat** and wait until completed
7. Run REDRIVER2

### After you've done all the steps
You also may need MSVC++ Redist if you haven't already installed:
https://aka.ms/vs/16/release/vc_redist.x86.exe
https://aka.ms/vs/16/release/vc_redist.x64.exe

## Installing on Linux
0. Dump both of your **Driver 2** CDs to ISO or BIN/CUE file (use CDMage or UltraISO)
1. Your game folder next referred as **<your_redriver2_folder>**
2. Install dependencies (Ubuntu `apt-get install libsdl2 libopenal`, RHEL/Fedora: `dnf install SDL2 openal-soft`)
3. Download the [latest release](https://github.com/OpenDriver2/REDRIVER2/releases) or [artifact](https://ci.appveyor.com/project/SoapyMan/redriver2/branch/master) and extract it to **<your_redriver2_folder>**
4. Install java runtime
5. Run **_convert_cd_fmv_xa.sh** and wait until completed
6. Launch ./REDRIVER2

Don't forget to check [control mapping](https://github.com/OpenDriver2/REDRIVER2/wiki/Controls) 

Enjoy the improved Driver 2 PC version without emulation!

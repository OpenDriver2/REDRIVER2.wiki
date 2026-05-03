Pull requests which drastically alter the structure or architecture of the code will not be accepted. 
This is to maintain "sanity" whilst going back through code, comparing to the original MIPS disassembled output.
Best pull requests are which resolve bugs, finish existing decompiled methods, improve readability, introduce new decompiled methods and improve code documentation.

It's also good to see which issues have more priority to work with here:
https://github.com/OpenDriver2/REDRIVER2/contribute

# Building for Windows

0. Clone repository **with submodules** using any GIT UI application OR
- type in command prompt `git clone --recurse-submodules git@github.com:OpenDriver2/REDRIVER2.git`
1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/vs/community/) with C++ support and Windows application development
2. Launch `windows_dev_prepare.ps1`. Needed Visual Studio 2022 will be opened automatically with solution file.
3. Select `Release_Dev x64` configuration and press Ctrl+B or F7 to build entire solution.

# Building for Linux
0. Clone repository **with submodules** in terminal `git clone --recurse-submodules git@github.com:OpenDriver2/REDRIVER2.git`
1. Install dependencies:
- Ubuntu: `apt-get install libsdl2-dev libopenal-dev libjpeg-turbo8-dev`
- RHEL/Fedora: `dnf install SDL2-devel openal-soft-devel libjpeg-turbo-devel`
2. Install Premake5 and build
```bash
cd src_rebuild
curl https://github.com/premake/premake-core/releases/download/v5.0.0-beta1/premake-5.0.0-beta1-linux.tar.gz -Lo premake5.tar.gz
tar xvf premake5.tar.gz

cd build && make config=release_dev_x64
```
# CI/CD builds

Project is configured to use [AppVeyor](https://www.appveyor.com/). Be sure to check [configuration file](https://github.com/OpenDriver2/REDRIVER2/blob/master/appveyor.yml) and [build scripts](https://github.com/OpenDriver2/REDRIVER2/tree/master/.appveyor) for your fork.

You can also find [nightly builds](https://ci.appveyor.com/project/SoapyMan/redriver2/branch/master) or the latest [release builds](https://github.com/OpenDriver2/REDRIVER2/releases) as well.

# Game Content
See [Wiki/Installation Instructions](https://github.com/OpenDriver2/REDRIVER2/wiki/Installation-instructions)

# Where help is needed?
As the main game decompilation is now completed and refactoring is mostly completed, now we're looking for:
- Specific platform programmers like for Raspberry Pi, Android, *printers* etc
- Web version/emscripten programmers
- Playstation programmers who can fix the most bugs of current PSX build and add features from PC port to it
- Programmers who can make native re-implementations of PSX APIs for [Psy-Cross layer](https://github.com/OpenDriver2/REDRIVER2/tree/master/src_rebuild/PsyX)
- Testers and players!

# Extra information about the code

### Markers for decompiled function names, code, etc
- [D] = decompiled
- [T] = debugged and tested
- [A] = altered code - debugging purposes or not being able to compile or run.... Can be used anywhere in the code, structures etc

### Binaries used to decompile the game
- **SLES-02996/SLES-12996** - 1.0 Italian version (look for `ITALIAN.SYM` existence)
- **SLES-02997/SLES-12997** - 1.0 Spanish version (look for `SPANISH.SYM` existence)
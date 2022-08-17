### 1. Download/install the required software

To compile on Windows, you will need to download and install:
* [Git](https://git-scm.com/download/win)
* [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/) (compiler and english language pack)
* [vcpkg](https://github.com/Microsoft/vcpkg) (package manager)

### 2. Set up vcpkg

Make sure to follow full installation of `vcpkg`, per [Official Quickstart](https://github.com/Microsoft/vcpkg#quick-start) execute the following in _cmd_ or _Powershell_:

To open Powershell navigate to your desired directory and choose `Open PowerShell window here` (shift + right click).

If you prefer `cmd` (command prompt) click on your `Start` windows button or just use the windows key on your keyboard and search for `cmd` then navigate to your desired directory using `cd` e.g. you want to have your vcpkg folder on root of your C drive:
```
cd C:\
```
Then you can safely proceed with configuring vcpkg:

```
git clone https://github.com/opentibiabr/vcpkg
cd vcpkg
.\bootstrap-vcpkg.bat
```

## Install dependencies
* Choose 32 or 64 bit or both. This will take some time so be patient.
* 32 bit: ```.\vcpkg install wxwidgets boost-asio boost-filesystem boost-iostreams boost-lockfree boost-spirit boost-system boost-thread boost-variantlibarchive freeglut```
* 64 bit: ```.\vcpkg install --triplet x64-windows wxwidgets freeglut libarchive boost-asio boost-filesystem boost-iostreams boost-lockfree boost-spirit boost-system boost-thread boost-variant```
* Make libraries available to Visual Studio ```./vcpkg integrate install```

### 3. Download the source code

* ```git clone --recursive https://github.com/opentibiabr/remeres-map-editor.git```

## Build and run
* Open ```rme\vcproj\RME.sln``` in Visual Studio
* Choose Debug or Release and Win32 or x64 in the toolbar
* Open generated rme.exe

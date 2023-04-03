# Microsoft Visual Studio 2022 with Solution

## 1. Download/install the required software

To compile on Windows, you will need to download and install:
* [Git](https://git-scm.com/download/win)
* [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/) (compiler and english language pack)
* [vcpkg](https://github.com/Microsoft/vcpkg) (package manager)

## 2. Set up vcpkg

Make sure to follow full installation of `vcpkg`, per [Official Quickstart](https://github.com/Microsoft/vcpkg#quick-start) execute the following in _cmd_ or _Powershell_:

To open Powershell navigate to your desired directory and choose `Open PowerShell window here` (shift + right click).

If you prefer `cmd` (command prompt) click on your `Start` windows button or just use the windows key on your keyboard and search for `cmd` then navigate to your desired directory using `cd` e.g. you want to have your vcpkg folder on root of your C drive:
```
cd C:\
```
Then you can safely proceed with configuring vcpkg:

```
git clone https://github.com/microsoft/vcpkg
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg integrate install
```
Execute the following command in _Powershell_ with Administrator permission to set vcpkg environment variable: 

```powershell
[System.Environment]::SetEnvironmentVariable('VCPKG_ROOT','C:\vcpkg', [System.EnvironmentVariableTarget]::Machine)
```

## 3. Download the source code

```
cd C:\ 
git clone --recursive https://github.com/opentibiabr/remeres-map-editor.git
```

## 4. Install libraries

* The libs are installed automatically following the next step.


## 5. Build
* Open ```vcproj\RME.sln```. This should launch Visual Studio.
* Choose build configuration from the drop downs (Release and x64).
* To start compiling **press F7**.
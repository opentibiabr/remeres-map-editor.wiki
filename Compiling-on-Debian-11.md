## Supported OS

- Debian 11

## 1. Install the required software

The following command will install Git, CMake, a compiler and the libraries used by Remere's Map Editor. 

Git will be used to download the source code, and CMake will be used to generate the build files.

```
sudo apt update
sudo apt dist-upgrade
sudo apt-get install libasio-dev nlohmann-json3-dev libfmt-dev libxi-dev libgl1-mesa-dev libglu1-mesa-dev mesa-common-dev libxrandr-dev libxxf86vm-dev libglib2.0-dev at-spi2-core libwxgtk3.0-gtk3-dev libarchive-dev freeglut3-dev libxmu-dev libdbus-1-dev libxtst-dev
```

Update cmake

```
sudo apt remove --purge cmake
hash -r
sudo apt install pip
sudo pip install cmake --upgrade
cmake --version
```

Update gcc

```
- Edit repository file: 
sudo nano /etc/apt/sources.list

- Append these lines to the end:
deb http://deb.debian.org/debian testing main contrib non-free
deb-src http://deb.debian.org/debian testing main contrib non-free
- Save the file.

sudo apt update
sudo apt install gcc-11 -t testing && sudo apt install g++-11 -t testing
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 11 
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 11
gcc-11 --version
g++-11 --version
```

Install vcpkg

```
cd ~
git clone https://github.com/microsoft/vcpkg
cd vcpkg
./bootstrap-vcpkg.sh
cd ..
```

## 2. Download the source code

```
git clone --depth 1 https://github.com/opentibiabr/remeres-map-editor.git
cd canary
```

## 3. Checkout nightly branch (optional)

```
git checkout main
```

## 4. Folder structure

```
.
├── remeres-map-editor
└── vcpkg
```

## 5. Configure and build

```
mkdir build && cd build
cmake ..
cmake --build . --config Release
```
---
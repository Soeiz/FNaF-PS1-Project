# Five Nights at Freddy's for PlayStation (1998)
This project has been made with the purpose of porting the full original Five Nights at Freddy's game for Sony PlayStation.
Disclaimer: This is a fan-project maintained by its community, we aren't endorsed by Scott Cawthon or Clickteam.

# Building
This project uses PsyQ SDK with [Nugget's bare-metal libraries and build scripts](https://github.com/pcsx-redux/nugget) for modern operating systems.
Follow the instructions below to compile the project from source:

## Setup MIPSEL Toolchain
### Windows
You can setup a pre-built MIPS toolchain by copy-pasting the following into a command prompt:
```
powershell -c "& { iwr https://raw.githubusercontent.com/grumpycoders/pcsx-redux/main/mips.ps1 | iex }"
```
Then, open a new command prompt, and type the following:
```
mips install 11.2.0
```
### Linux
mipsel-linux-gnu toolchain is available in most of Debian-based and Arch-Based Distributions
For Debian derivatives (e.g. Ubuntu, MX Linux, Linux Mint/Lite...)
```
sudo apt install -y make gcc-mipsel-linux-gnu g++-mipsel-linux-gnu binutils-mipsel-linux-gnu
```
On Arch derivatives (e.g. Manjaro), the mipsel environment can be installed from [AUR](https://wiki.archlinux.org/title/Arch_User_Repository): [mipsel-linux-gnu-binutils](https://aur.archlinux.org/packages/mipsel-linux-gnu-binutils) and [mipsel-linux-gnu-gcc](https://aur.archlinux.org/packages/mipsel-linux-gnu-gcc) using your AUR helper of choice:
```
yay -S make mipsel-linux-gnu-binutils mipsel-linux-gnu-gcc
```
## Clone source-code using git
Download/Clone this repository by clicking "Code" and "Download ZIP" or by typing the following command in your Command Prompt or Linux Terminal
```
git clone https://github.com/Soeiz/FNaF-PS1-Project.git
```
(you must have [GIT](https://git-scm.com/) installed in your operating system.)

## Setup PsyQ SDK
1. Download the PsyQ SDK converted libraries from [psx.arthus mirror](http://psx.arthus.net/sdk/Psy-Q/psyq-4.7-converted-full.7z)
2. Create `psyq` folder or use `Extract files...` to `mips` folder, extract the content of `psyq-4.7-converted-full.7z` in `FNaF-PS1-Project\mips\psyq`. You should now have `FNaF-PS1-Project\mips\psyq\include` and `FNaF-PS1-Project\mips\psyq\lib`.
## Compiling source-code
Before actually building the game, make sure you have MIPSEL Toolchain installed in your Operating System by using `make --version`.
1. Change your current directory to game's source directory using `cd`.
2. Type the following in your terminal
```
make clean && make
```
3. Check if the `FNAF1.bin` and `FNAF1.cue` files exist in your directory and run it using a legal Sony PlayStation emulator. (DuckStation recommended for Hardware-accurate experience)  

Project's Discord server: https://discord.gg/DQbWVtKHnw
Official Gamejolt Page: https://gamejolt.com/games/FNAF-ps1/832993

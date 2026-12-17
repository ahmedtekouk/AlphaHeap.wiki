# Installation of AlphaHeap library

## Install for Linux/Unix Systems
### Install Using Compressed file (`tar.gz`):
1. You need the package **`tar`** to extract the `tar.gz` file
- Install it from terminal from **Debian/Ubuntu** Systems :
```bash
sudo apt update && sudo apt install tar
```
- On **Red Hat/Fedora** Systems:
```bash
sudo dnf update && sudo dnf install tar
```
- On **ArchLinux** Systems:
```bash
sudo pacman -S tar 
```
- If package manager shows "Net Upgrade Size" with 0.00 MB So don't complete the installation process, else complete it.

2. Download the `tar.gz` file from [Release v1.2a Page](https://github.com/ahmedtekouk/AlphaHeap/releases/tag/v1.2a).
- That's name : `AlphaHeap-v1.2a-Lib.tar.gz`

3. Now Extract The `tar.gz` file using these commands in you Terminal :
```bash
cd path/to/your/library/downloaded/file/folder # Go To the folder where is it the tar.gz file downloaded (like ~/Downloads)
tar -xvf AlphaHeap-v1.2a-Lib.tar.gz # Extract tar.gz file to a normal folder
cd AlphaHeap-v1.2a # Enter to the folder of library
```

4. Read the README.md in any text editor you have or by this command :
```bash
cat README.md
```
- **Very Important!**: Do not forget reading `LICENSE` file.

5. Copy the library files to your project using this command :
```bash
cp -r src/ path/to/your/project
```

6. And now you can use the library in your project by including `aheap.h` and start using library functions.

# About

These are in-class notes regarding the differences between the Windows and Linux/BSD file systems, as well as the difference(s) between 32-bit and 64-bit architectures.

# Windows File System

* Current file system in use: New Technology File System (NTFS)
* Root: C:\ 

### Important Directories

* Program Files (Program Files (32-bit) (Can only address, or use, 4GB of RAM)
* Program Files x86 (64-bit) (Can address 16x1024^6 GB!!!!)
* DLLs (Dynamic Linking Libraries): It tells a language that an app is written in (C#, Ruby, Python, etc) to tell the OS how to the OS. They act as a translator between apps and the OS. 

### Windows Directory Commands

* dir: display Windows directories
* cd: change directory

# Linux and BSD File System

* Current file system: various
* Root: / 

### Important Directories

* /lib: library (what allow an application to talk to the OS)
* /bin: binary (something that has been compiled)
* /etc: stores vital configuration files for the OS

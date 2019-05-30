# C64 Playground WIKI

As the project title suggests, this is a repository that contains some C64 Assembly code, hope it may help you.

## External references

The following is a collection of noticeable source sites:

### Specs

* http://www.6502.org/tutorials/6502opcodes.html - 6502 OP Code, a quick and efficent reference guide
* http://sta.c64.org/cbm64mem.html - The C64 Memory map
* http://codebase64.org - One of the most important code and article repository for C64
* https://csdb.dk - The C64 Scene Database

### Articles
* http://www.antimon.org/code.asp - This is probably the holy bible for start programming with C64 (at least it was for me)
* https://github.com/petriw/Commodore64Programming
* https://dwheeler.com/6502/oneelkruns/asm1step.html - An assembly friendly guide

### Resources
* http://kofler.dot.at/c64/
* http://www.beigerecords.com/c64music.html

## Emulators

### Vice
Vice is propably the most famous emulator for C64. It contains several internal and included tools to improve the emulation's experience.

### c1541
If you want to develop with C64 using native assemblers like _Turbo Assembler_ or _Turbo Macro Pro_, you'll probably need to use this disk tool.
Some hints:

Create a disk image called disk1 and attach it to the current console session.

``
c1541 -format disk1,id d64 disk1.d64 -attach disk1.d64
``

Read disk content from the attached disk image

``
list
``

Read a .seq file from the attached disk image and write to the host directory

``
read "filename,s"
``

Write a .seq file from host to the attached disk image

``
write "filename" "filename,s"
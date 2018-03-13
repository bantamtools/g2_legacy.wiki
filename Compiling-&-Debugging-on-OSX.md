# Install some stuff
* https://launchpad.net/gcc-arm-embedded has the arm gcc we need.  Download the OSX tarball and put it in your path.
* Install the JLink Package
  * https://www.segger.com/downloads/jlink

* Estee: this is the wrong toolchain:
>sudo port install arm-none-eabi-gcc

* To install toolchain, from inside g2/Tools:
> make


# Building
* git clone https://github.com/omco/g2/ && git checkout omc _(or ask tom which branch)_
* Open XCode, update settings.h to point to settings_othermill.h, and build.
* Switch to **g2v9i** target, or whatever board you have.
* Build

# Loading, debugging
* Connect segger jlink to the board.
* Power on Othermill & run ./JLinkGDBServer in its own terminal (it will take the terminal over until it quits).  If it fails to find an othermill, switch the ribbon cable to the other direction and try again.
  * `JLinkGDBServer -USB -device ATSAM3X8C -endian little -if JTAG -speed auto -noir`
* in g2/TinyG directory, run arm-none-eabi-gdb (we run it here so it picks up the .gdbinit in that directory); gdb should mention that it connected to JLinkGDBServer.  If not, figure out why JLinkGDBServer quit.

To load a new file: load bin/g2v9i/foo.elf, monitor reset (reset the power), continue (unpause the processor)

To load symbols: symbol-file bin/g2v9i/foo.elf
Breakpoints and looking at memory and single stepping are just like normal GDB.  It's all in C++ so it's kind of a pain.

Any bugs in this readme, please update it and tell Tom.
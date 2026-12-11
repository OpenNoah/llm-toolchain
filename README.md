toolchain
=========

Scripts for building gcc toolchain for mipsel-linux

Building
--------

On a Debian/Ubuntu-like build host, install the prerequisites:

    sudo apt-get install g++ make wget gawk texinfo python3-dev \
        libgmp-dev libmpfr-dev

gawk is required by glibc; texinfo, python3-dev and the GMP/MPFR
headers are required by gdb (gdb 18+ errors out without them).

Kernel headers are installed from a Linux tree, expected at
../linux-new by default (override with make KERNEL=...). The CI
uses OpenNoah/linux-new @ np-5.17.3.

Note: may need to add mipsel-linux/bin to PATH

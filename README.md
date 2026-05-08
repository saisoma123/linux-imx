Linux kernel
============

There are several guides for kernel developers and users. These guides can
be rendered in a number of formats, like HTML and PDF. Please read
Documentation/admin-guide/README.rst first.

In order to build the documentation, use ``make htmldocs`` or
``make pdfdocs``.  The formatted documentation can also be read online at:

    https://www.kernel.org/doc/html/latest/

There are various text files in the Documentation/ subdirectory,
several of them using the reStructuredText markup notation.

Please read the Documentation/process/changes.rst file, as it contains the
requirements for building and running the kernel, and information about
the problems which may result by upgrading your kernel.


Build instructions for modified TimeGuard FEC:

`export ARCH=arm`

`export CROSS_COMPILE=arm-linux-gnueabihf-`

`make M=drivers/net/ethernet/freescale modules`

If a fec.ko file is not produced in the output, you will have to rebuild the kernel image, and re-run the Freescale instructions:
Note that for the .config file, you will have to copy over the imx6q.config file from the IMX6Q and paste that into the .config file

`make ARCH=arm olddefconfig`

`./scripts/config --module CONFIG_FEC`

`make ARCH=arm olddefconfig`

`grep '^CONFIG_FEC=' .config`

`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j"$(nproc)" zImage modules dtbs`

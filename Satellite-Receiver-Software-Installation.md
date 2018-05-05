After building and installing Bitcoin FIBRE, GNU Radio and the gr-osmosdr, the
next is to compile the blocks the compose the receiver. To do so, at the root
folder of the repository, run:

```
make
```

This will essentially do the following two steps:

1. Install the GNU Radio modules from the
   [`gr-framers`](https://github.com/gr-vt/gr-framers) project by running:

   ` ./install_gr_framers.sh`

2. Install the Blockstream GNU Radio modules:

    `./install_mods.sh`

## Possible Issues:

1. Path for Python modules

   Ensure that your PYTHONPATH environment variable is set to the installed
   location of `gr-framers` and `gr-mods`. Usually
   `/usr/local/lib64/python2.7/site-packages` on redhat/fedora or
   `/usr/local/lib64/python2.7/dist-packages` on ubuntu.

2. Path for shared libraries

   Ensure your `LD_LIBRARY_PATH` environment variable is set. Typically
   `/usr/local/lib64`.

3. GNU Radio development package

    If you see the error *Could not find a package configuration file provided
    by "Gnuradio"* during the `cmake` step of the above build, meaning
    `GnuradioConfig.cmake` or `gnuradio-config.cmake` files were not found, make
    sure to install the `gnuradio-devel` or `gnuradio-dev` package.

4. Permission to access the RTL-SDR dongle

    When running the receiver, your user needs to have permission to access the
    RTL-SDR. Try running `rtl_test` and check if it works. If it does not, but
    `sudo rtl_test` does work, try adding your user to the `rtlsdr` group. That
    is, `usermod -a -G rtlsdr your_user`.

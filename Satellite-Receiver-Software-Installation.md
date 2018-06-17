After building and installing GNU Radio and OsmoSDR, the next step is to compile
the blocks that compose the Blockstream Satellite receiver. To do so, at the
root folder of the repository, run:

```
make
sudo make install
```

This will essentially do the following steps:

1. Clone and install the GNU Radio modules from the
   [`gr-framers`](https://github.com/gr-vt/gr-framers) project.

2. Build the Blockstream GNU Radio modules.

3. Install the Blockstream Satellite receiver applications.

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

Further issues are listed at the
[[Frequent Issues and Questions page|Frequent-Issues-and-Questions]].


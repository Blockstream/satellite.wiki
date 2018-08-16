## Build from Source and Install

After installing GNU Radio and OsmoSDR, the next step is to build and install
the building blocks of the Blockstream Satellite receiver. To do so, at the root
folder of the repository, run:

```
$ make framers
$ sudo make install-framers
$ make mods
$ sudo make install-mods
```

Subsequently, build and install the Blockstream Satellite receiver applications:
```
$ make
$ sudo make install
```

### Possible Issues:

1. Path for Python modules

   Ensure that your PYTHONPATH environment variable is set to the installed
   location of `gr-framers` and `gr-mods`. Usually
   `/usr/local/lib64/python2.7/site-packages` on Red Hat/Fedora or
   `/usr/local/lib64/python2.7/dist-packages` on Ubuntu.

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

## Blockstream Satellite ISO

As mentioned in the previous page, instead of building and installing the
software yourself you can download a ready-to-use Fedora 27 ISO image with
Blockstream Satellite receiver installed:

[Blockstream Satellite ISO Image](https://my.pcloud.com/publink/show?code=XZQyrf7ZNmuHB65tbM8s83yAjF47i8tofrIy)

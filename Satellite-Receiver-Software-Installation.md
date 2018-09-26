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

1. `blockstream` or `framers` cannot be found ("ImportError")

   Ensure that Python can load modules from the location where `gr-framers` and
   `gr-blockstream` were installed. See the information in
   [[Import Error (FAQ page).|Frequent-Issues-and-Questions#import_error]]

2. Segmentation fault

   If running the system on a Red Hat-derived distributions, a quick test is to
   set the `LD_LIBRARY_PATH` environment variable to include the
   `/usr/local/lib` (or `/usr/local/lib64`) path. If this is not the case or if
   this does not solve the segmentation fault, please refer to the debugging
   information in
   [[Segmentation Fault (FAQ page)|Frequent-Issues-and-Questions#seg_fault]].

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

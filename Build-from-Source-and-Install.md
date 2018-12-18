## Dependencies

Two software components are needed in order to build and install the Blockstream
Satellite receiver from source:

>GNU Radio: http://gnuradio.org (Version 3.7.10 or greater)
>
>gr-osmosdr: https://github.com/osmocom/gr-osmosdr

When installing these, just make sure to pick suitable versions. Blockstream
Satellite works with GNU Radio version 3.7.10 or later.

In case you are flexible with the distribution/release that you can use, we
advise using one of the following, where GNU Radio 3.7.11 is available:

- Ubuntu bionic (18.04)
- Fedora 27
- Fedora 28

The following commands attempt to install GNU Radio version 3.7.11, but you can
try 3.7.10 or any later version in case 3.7.11 is not available in your system:

**Debian/Ubuntu**:
```
apt install gnuradio=3.7.11* gr-osmosdr
```

**Fedora**

```
dnf install gnuradio-3.7.11 gr-osmosdr
```

**RHEL/CentOS**

```
yum install gnuradio-3.7.11 gr-osmosdr
```

**NOTE 1:** For the Fedora/RHEL/CentOS distributions, you will also need to
install the GNU Radio development package. Run:

```
# On Fedora
dnf install gnuradio-devel

# On RHEL/CentOS
yum install gnuradio-devel
```

**NOTE 2:** In CentOS, you need the EPEL package (or another source) in order to
find the `gnuradio` and `gr-osmosdr` packages. You can install using:

```
yum install epel-release
```

## Build from Source and Install

After installing GNU Radio and OsmoSDR, the next step is to build and install
the building blocks of the Blockstream Satellite receiver. To do so, at the root
folder of the `satellite` repository, run:

```
$ make framers
$ sudo make install-framers
$ make blocksat
$ sudo make install-blocksat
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



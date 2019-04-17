## Dependencies

### GNU Radio and GrOsmoSDR

The two main prerequisites to build and install the Blockstream Satellite
receiver from source are:

- GNU Radio: http://gnuradio.org (Version 3.7.10 or greater)
- gr-osmosdr: https://github.com/osmocom/gr-osmosdr

When installing these, just make sure to pick suitable versions. Blockstream
Satellite works with GNU Radio version 3.7.10 or later.

In case you are flexible with the distribution/release that you can use, we
advise using one of the following, where GNU Radio 3.7.11 is available:

- Ubuntu bionic (18.04)
- Fedora 28
- CentOS 7

The following commands attempt to install GNU Radio version 3.7.11, but you can
try 3.7.10 or any later version in case 3.7.11 is not available in your system:

**Debian/Ubuntu**:
```
apt install gnuradio=3.7.11* gr-osmosdr
```

**Fedora**

```
dnf install gnuradio-3.7.11 gr-osmosdr gnuradio-devel
```

**RHEL/CentOS**

```
yum install gnuradio-3.7.11 gr-osmosdr gnuradio-devel
```

**NOTE 1:** For the Fedora/RHEL/CentOS distributions, note that the GNU Radio
development package (`gnuradio-devel`) package is also needed. It is included in
the above commands.

**NOTE 2:** In CentOS, you need the EPEL package (or another source) in order to
find the `gnuradio` and `gr-osmosdr` packages. You can install it using:

```
yum install epel-release
```

### Other Dependencies

Aside from GNU Radio and GrOsmoSDR, you should have `make`, `cmake` and
`swig`. For completeness, install the following packages before proceeding:

**Debian/Ubuntu**:
```
apt install make cmake swig pkg-config doxygen graphviz
```

**Fedora**
```
dnf install make cmake swig pkg-config doxygen graphviz gcc-c++ cppunit-devel
```

**RHEL/CentOS**

```
yum install make cmake swig pkg-config doxygen graphviz gcc-c++ cppunit-devel
```

## Build from Source and Install

### Build and install gr-blocksat and gr-framers

After installing prerequisites, the next step is to build and install the
building blocks of the Blockstream Satellite receiver, that is, the GNU Radio
Out-of-Tree (OOT) modules named `gr-blocksat` and `gr-framers`. To do so, at the
root folder of the `satellite` repository, run:

```
$ make framers
$ sudo make install-framers
$ make blocksat
$ sudo make install-blocksat
```

### Verify the Python packages

Before proceeding, ensure that the installed Python packages for *framers* and
*blocksat* can be found:

```
python -c "import framers; help(framers)"
python -c "import blocksat; help(blocksat)"
```

If nothing is displayed, then follow the solution in
[[Import Error (FAQ page)|Frequent-Issues-and-Questions#import_error]].
If you are on Fedora or CentOS, you will likely need to include the path as
follows:

```
export PYTHONPATH=/usr/local/lib64/python2.7/site-packages:$PYTHONPATH
```

### Verify the shared libraries

Also, to prevent any errors on the next steps, make sure that the shared
libraries from `framers` and `blocksat` that were installed above can indeed be
located by your system.

If your are on Ubuntu, you will likely need to run:

```
ldd /usr/local/lib/python2.7/dist-packages/blocksat/_blocksat_swig.so  | grep blocksat
```

Meanwhile, if you are on Fedora/CentOS, you will probably need to run:

```
ldd /usr/local/lib64/python2.7/site-packages/blocksat/_blocksat_swig.so | grep blocksat
```

If the result is `not found`, then follow the solution in
[[Segmentation Fault (FAQ page)|Frequent-Issues-and-Questions#seg_fault]]. This
will involve adding a path like `/usr/local/lib` (on Ubuntu) or
`/usr/local/lib64` (on Fedora/CentOS) to the search path of shared libraries,
as follows:

```
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH

# or

export LD_LIBRARY_PATH=/usr/local/lib64:$LD_LIBRARY_PATH
```

Once the Python packages and the shared libraries are within reach, move on to
the next step.

### Build and install the receiver applications

To do so, run:
```
$ make
$ sudo make install
```

> NOTE: In CentOS, depending on your GNU Radio installation, it is possible that
> you are only able to build and install the receiver applications that are
> console-only (without the GUI). This is the case when you see `Block key
> "qtgui_xxx" not found` during the `make` step.
>
> To do so, run:
> ```
> make GUI=0
> sudo make install
> ```
>
> Also, on a headless setup, you will need a virtual display server in order to
> build. You can follow the details on the
> [[FAQ page|Frequent-Issues-and-Questions#display_server]], but in summary you
> can overcome this by installing `xorg-x11-server-Xvfb` and running the
> build/install steps as follows:
>
> ```
> xvfb-run make GUI=0
> sudo make install
> ```

### Possible Issues:

1. `blocksat` or `framers` cannot be found ("ImportError")

   Ensure that Python can load modules from the location where `gr-framers` and
   `gr-blocksat` were installed. See the information in
   [[Import Error (FAQ page)|Frequent-Issues-and-Questions#import_error]].

2. *Block key "blocksat_xxx" not found*

   The above solution is applicable.

3. Segmentation fault

   If running the system on a Red Hat-derived distributions, a quick test is to
   set the `LD_LIBRARY_PATH` environment variable to include the
   `/usr/local/lib` (or `/usr/local/lib64`) path. If this is not the case or if
   this does not solve the segmentation fault, please refer to the debugging
   information in
   [[Segmentation Fault (FAQ page)|Frequent-Issues-and-Questions#seg_fault]].

4. GNU Radio development package

    If you see the error *Could not find a package configuration file provided
    by "Gnuradio"* during the `cmake` step of the above build, meaning
    `GnuradioConfig.cmake` or `gnuradio-config.cmake` files were not found, make
    sure to install the `gnuradio-devel` or `gnuradio-dev` package.

Further issues are listed at the
[[Frequent Issues and Questions page|Frequent-Issues-and-Questions]].



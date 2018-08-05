### Build and Installation

1. No binary package available for GNU Radio 3.7.10 or later

    If a package is not available for 3.7.10+, we recommend either looking for a
    repository that includes such a version or installing via PyBOMBS. For the
    latter, see the instructions in the
    [PyBOMBS repository](https://github.com/gnuradio/pybombs#quickstart).

2. Error during build: could not find `GnuradioConfig.cmake` or
   `gnuradio-config.cmake`.

    The complete error is *Could not find a package configuration file provided
    by "Gnuradio" with any of the following names: `GnuradioConfig.cmake,
    gnuradio-config.cmake`*.

    These tools are needed in order to build the modules that are used by the
    receiver (at `satellite/gr-mods/`). The role of these scripts is thoroughly
    described in the
    [GNU Radio wiki](https://wiki.gnuradio.org/index.php/OutOfTreeModulesConfig)
    . As explained there, these files are found in
    `$prefix/lib/cmake/gnuradio`, where `$prefix` is the path where GNU Radio is
    installed (e.g. `/usr/local`). If not sure about your own prefix, run:

    ```
    gnuradio-config-info --prefix
    ```

    Then, check whether `GnuradioConfig.cmake` or `gnuradio-config.cmake` is
    available there in the `lib/cmake/gnuradio` folder. If not, it is likely
    that you need to install a separate GNU Radio development package. These are
    named `gnuradio-devel` or `gnuradio-dev`, depending on distro. For example,
    on Fedora, use:

   ```
   sudo dnf install gnuradio-devel
   ```

3. `Block key "rtlsdr_source" not found`

    This can occur in case the `gr-osmosdr` package is not installed, so you
    should double check this first.

    Also, it can happen in case you have multiple GNU Radio installations, with
    conflicting `grc.conf` files. To verify whether this is the case, first
    check if "rtlsdr_source" is indeed missing. Search for `rtlsdr_source.xml`:

    ```
    sudo find / -name *rtlsdr_source.xml
    ```

    If GNU Radio is installed in prefix `/usr/local`, you would see it there:
    ```
    /usr/local/share/gnuradio/grc/blocks/rtlsdr_source.xml
    ```

    Now, check the paths for GNU Radio blocks in each of your `grc.conf`
    files. In particular, check if the above `rtlsdr_source` path is
    included. You can use:

    ```
    sudo find / -name grc.conf -exec \
        echo -e "\nBlock paths at {}:\n" \;\
        -exec grep "blocks_path" {} \;
    ```

    If `rtlsdr_source.xml` exists and a `grc.conf` points to its path, ensure
    that your GNU Radio Companion instance is loading this `grc.conf`.

4. Error during build *No rule to make target `swig/framers_swig.py`*:

    The complete error message is: `No rule to make target
    'swig/framers_swig.py', needed by 'swig/framers_swig.pyc'. Stop`.
    This refers to the `framers_swig.pyc` file, which is built and
    installed by `make framers; make install framers`. If you are
    seeing this error and you can confirm that the referred file
    exists within your Python `site-packages` or `dist-packages`
    folder (depending on distro), try building the Rx applications
    using parallel recipe execution, that is, using for example:

    ```
    make -j4
    ```

5. "CppUnit" required to compile mods

    Install the development CppUnit library. For example, on CentOS,
    run:

    ```
    sudo yum install cppunit-devel
    ```

6. Error `‘list’ object has no attribute ‘get’` on headless CentOS build.

    The build of the Rx applications (launched by `make`) relies on
    the GNU Radio Companion Compiler ("grcc") tool, which in turn
    requires a display server. To overcome this on a headless
    environment, you can build using X virtual framebuffer (Xvfb).

    On CentOS, you can install Xvfb using:
    ```
    sudo yum install xorg-x11-server-Xvfba
    ```

    Then, run "make" from inside a virtual window server using:
    ```
    xvfb-run make
    ```

    Furthermore, note that, in a headless environment, it is possible
    that your GNU Radio installation does not include
    [QT GUI](https://www.gnuradio.org/doc/doxygen/page_qtgui.html). You
    can double check that by launching an interactive Python shell and
    trying to import QT GUI:
    ```
    from gnuradio import qtgui
    ```

    If the above does not work, meaning you don't have QT GUI
    installed, the above build using `make` is still prone to
    failure. This is because the GUI-based Rx applications rely on QT
    GUI and the "grcc" tool attempts to find the GUI blocks during
    build. However, note that you can still build solely the non-GUI
    Rx applications. You can do so using:
    ```
    xvfb-run make GUI=0
    ```

### Receiver Execution

1. Permission to access the RTL-SDR dongle

    When running the receiver, your user needs to have permission to access the
    RTL-SDR. Try running `rtl_test` and check if it works. If it does not, but
    `sudo rtl_test` does work, you should configure your udev rules for your
    RTL-SDR device, see [the list of rules in the RTL-SDR repository](
    https://github.com/osmocom/rtl-sdr/blob/master/rtl-sdr.rules). If after that
    it still does not work for your user, you can try adding your user to the
    `rtlsdr` group. That is:

    ```
    usermod -a -G rtlsdr your_user`
    ```

2. ImportError: No module named xxx (for example "ImportError: No
   module named framers")

   Make sure that the `PYTHONPATH` environmental variable points to
   where the modules are installed in your system. In the given
   example, you can check running:

   ```
   sudo find / -name *framers_swig.py*
   ```

   If, for instance, you see that it is at
   `/usr/local/lib64/python2.7/site-packages/framers/`, then your
   PYTHONPATH must include `/usr/local/lib64/python2.7/site-packages`,
   in which case you would:

   ```
   export PYTHONPATH=/usr/local/lib64/python2.7/site-packages:$PYTHONPATH
   ```

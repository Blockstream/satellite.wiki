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
    receiver (at `satellite/gr-blocksat/`). The role of these scripts is
    thoroughly described in the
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

5. "CppUnit" required to compile blocksat

    Install the development CppUnit library. For example, on CentOS,
    run:

    ```
    sudo yum install cppunit-devel
    ```

6. <a name="display_server"></a> Error `‘list’ object has no attribute ‘get’` on headless CentOS build.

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

7. Unable to locate gnuradio via `apt-get`

    When trying to install `gnuradio` in Ubuntu via `apt-get`, you see:

    ```
    $ sudo apt-get install gnuradio
    Reading package lists... Done
    Building dependency tree
    Reading state information... Done
    E: Unable to locate package gnuradio
    ```

    This is likely because "Universe" Ubuntu repositories are disabled. Proceed
    with the following steps:

    1. Open "System Settings", then "Software & Updates".
    2. Enable downloads from "Community-maintained free and open-source software (universe)".
    3. Close and reload.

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

2. <a name="import_error"></a>ImportError: No module named xxx (for example
   "ImportError: No module named framers")

   Make sure that the Blockstream Satellite receiver Python modules can be found
   in your system. Assuming 64-bit systems, the default path will either be
   `/usr/local/lib64/python2.7/site-packages` on RedHat/Fedora or
   `/usr/local/lib/python2.7/dist-packages` on Ubuntu. Double check by looking
   into one of these directories and searching for `framers` and `blocksat`
   folders.

   In case you can't find these folders, you can manually discover where the
   modules are located. For example, by running:

   ```
   sudo find / -name *framers_swig.py*
   ```

   If, for instance, you verify that the modules are indeed located at
   `/usr/local/lib64/python2.7/site-packages/`, then Python must be able to find
   modules in this path. You can check the directories on your Python path
   (including default paths) by running:

   ```
   python -c "import sys; print '\n'.join(sys.path)"
   ```

   In case the directory of interest is not included in the list by default, you
   can add it using the `PYTHONPATH` environmental variable. This variable holds
   a colon-separated list of directories. In the given example, you would add
   the directory by executing:

   ```
   export PYTHONPATH=/usr/local/lib64/python2.7/site-packages:$PYTHONPATH
   ```

3. <a name="seg_fault"></a>Segmentation fault

    If when running the receiver the program exits due to `segmentation fault`,
    you can check whether this is related to the Blockstream Satellite GNU Radio
    out-of-tree (OOT) modules. By OOT modules, we mean the `framers` and
    `blocksat` modules, the former within the `gr-framers` folder and the latter
    within the `gr-blocksat` folder of the root folder in this project. In the
    sequel, we will take the `blocksat` module as reference in the examples, but
    the same procedure applies to the `framers` module.

    Before starting to debug, ensure that `ldconfig` is (or was) executed after
    module installation. This step is automatically executed when running `sudo
    make install-blocksat` or `sudo make install-framers`. Hence, it can be
    skipped in case you installed the modules using the instructed "make
    install" commands (check the install logs).

    Next, you should verify that the "blocksat" (or "framers") module can be
    successfully imported in Python. To do so, run:

    ```
    python2.7 -c "import blocksat"
    ```

    If nothing is printed, it means that the module can indeed be imported. The
    segmentation fault is likely not related to this module, so try the same on
    the other module ("framers"). In contrast, if you see segmentation fault, we
    advise to debug shared libraries.

    There are two things to verify regarding shared libraries: 1) that they can
    be located and 2) that they can be correctly loaded. To double check that
    the *blocksat* shared libraries can be found, you can inspect the `ldd`
    output on the swig-generated shared library files. For example, assuming
    that your library path is at `/usr/local/lib/python2.7/dist-packages`
    (e.g. on Ubuntu), you can run:

    ```
    ldd /usr/local/lib/python2.7/dist-packages/blocksat/_blocksat_swig.so  | grep blocksat
    ```

    If your library is instead at `/usr/local/lib64/python2.7/site-packages`
    (e.g. on Fedora), run:

    ```
    ldd /usr/local/lib64/python2.7/site-packages/blocksat/_blocksat_swig.so | grep blocksat
    ```

    The above command should point to the shared library `.so` file. If,
    instead, you see "not found", double check that the location of the module's
    library is indeed being searched by the Linux program loader. First, check
    the directories listed or included in `/etc/ld.so.conf`. If the directory of
    interest is not in this list, you can include it by using the
    `LD_LIBRARY_PATH` environmental variable. This variable is a colon-separated
    set of directories, so that, for example, to add the path `/usr/local/lib`
    you can run:

    ```
    export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
    ```

    When the above `ldd` command already points to the shared library file, but
    the `import blocksat` Python command still fails, then it is likely that
    the problem is in the library itself. This can be inspected by looking at
    the library loading logs. To do so, set the `LD_DEBUG` environmental
    variable to `libs` and then attempt to import the module in Python. For
    example, for the `blocksat` module, run:

    ```
    LD_DEBUG=libs python -c "import blocksat" 2>&1 | grep "blocksat"
    ```

    Subsequently, check the occurrences of "blocksat" in the logs and check
    whether they are error-free. If not, then there is probably a problem in the
    source code. In this case, please feel free to raise an issue or contact us
    directly.


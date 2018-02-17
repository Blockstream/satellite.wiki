After building and installing Bitcoin FIBRE, GNU Radio and the gr-osmosdr, using
this repository, run the following:

1. Install the GNU Radio modules from the
   [`gr-framers`](https://github.com/gr-vt/gr-framers) project by running:

   ` ./install_gr_framers.sh`

2. Install the Blockstream GNU Radio modules:

    `./install_mods.sh`

## Possible Issues:

Ensure that your PYTHONPATH environment variable is set to the installed
location of `gr-framers` and `gr-mods`. Usually
`/usr/local/lib64/python2.7/site-packages` on redhat/fedora or
`/usr/local/lib64/python2.7/dist-packages` on ubuntu.

Ensure your `LD_LIBRARY_PATH` environment variable is set. Typically
`/usr/local/lib64`

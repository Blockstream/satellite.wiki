Three software components are needed to utilize Blockstream Satellite:

>Bitcoin FIBRE: http://bitcoinfibre.org
>
>GNU Radio: http://gnuradio.org (Version 3.7.10 or greater)
>
>gr-osmosdr: https://github.com/osmocom/gr-osmosdr

# GNU Radio and OsmoSDR Installation

The two easiest options to install GNU Radio and OsmoSDR are either to
use binary packages or use PyBOMBS.

## From Binary Package Manager

Make sure that you install GNU Radio 3.7.10 or later. The following
commands attempt to install 3.7.11, but you can try 3.7.10 or any
later version in case 3.7.11 is unavailable.

**Debian/Ubuntu and derivates**:
```
apt install gnuradio=3.7.11\* gr-osmosdr
```

**Fedora**

```
dnf install gnuradio-3.7.11* gr-osmosdr
```

**RHEL/CentOS**

```
yum install gnuradio-3.7.11* gr-osmosdr
```

**NOTE:** It is possible that you will also need to install the
development package. For example, on Fedora:
```
dnf install gnuradio-devel
```

## Using PyBOMBS

Please follow the instructions that are provided in
[github.com/gnuradio/pybombs](https://github.com/gnuradio/pybombs#quickstart).

The default PyBOMBS recipe named `gnuradio-default` installs GNU Radio
and gr-osmosdr, as explained in the above link.


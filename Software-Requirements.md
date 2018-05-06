Three software components are needed to utilize Blockstream Satellite:

>Bitcoin FIBRE: http://bitcoinfibre.org
>
>GNU Radio: http://gnuradio.org (Version 3.7.10 or greater)
>
>gr-osmosdr: https://github.com/osmocom/gr-osmosdr

# GNU Radio Installation

The two easiest options to install GNU Radio are either to use binary
packages or use PyBOMBS.

## From Binary Package

Make sure that you install GNU Radio 3.7.10 or later. The following
commands attempt to install 3.7.12, but you can try 3.7.10 or 3.7.11
in case 3.7.12 is unavailable.

**Debian/Ubuntu and derivates**:
```
apt install gnuradio=3.7.12\*
```

**Fedora**

```
dnf install gnuradio-3.7.12*
```

**RHEL/CentOS**

```
yum install gnuradio-3.7.12*
```

**NOTE:** It is possible that you will also need to install the
development package. For example, on Fedora:
```
dnf install gnuradio-devel
```

## From PyBOMBS

Please follow the instructions from
[github.com/gnuradio/pybombs](https://github.com/gnuradio/pybombs#quickstart).

# GR OsmoSDR

Install the `gr-osmosdr` package. For example, in Ubuntu/Debian, run:

```
apt install gr-osmosdr
```

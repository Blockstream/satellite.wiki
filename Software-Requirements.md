Three software components are needed to utilize Blockstream Satellite:

>Bitcoin FIBRE: http://bitcoinfibre.org
>
>GNU Radio: http://gnuradio.org (Version 3.7.10 or greater)
>
>gr-osmosdr: https://github.com/osmocom/gr-osmosdr
>
>Blockstream Satellite Receiver: https://github.com/Blockstream/satellite

# GNU Radio Installation

The two easiest options to install GNU Radio are either to use binary
packages or use PyBOMBS.

## From Binary Package

**Debian/Ubuntu and derivates**:
```
apt install gnuradio
```

**Fedora**

```
dnf install gnuradio
```

**RHEL/CentOS**

```
yum install gnuradio
```

**Archlinux**
```
pacman -S gnuradio
```

**Gentoo Linux**
```
emerge net-wireless/gnuradio
```

**NOTE:** It is possible that you will also need to install the
development package. For example, on Fedora:
```
dnf install gnuradio-devel
```

## From PyBOMBS

Please follow the instructions from
[github.com/gnuradio/pybombs](https://github.com/gnuradio/pybombs#quickstart).

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-generate-toc again -->
**Contents**

- [Blocksat Receiver](#blocksat-receiver)
    - [GUI Mode](#gui-mode)
    - [Console-only Mode](#console-only-mode)
    - [Frequency Scan Mode](#frequency-scan-mode)
    - [Split Receiver Mode](#split-receiver-mode)
- [Bitcoin FIBRE](#bitcoin-fibre)
- [Satellite API](#satellite-api)
- [Running on Raspberry Pi](#running-on-raspberry-pi)
    - [Bitcoin FIBRE's cross-compilation from Ubuntu 18.04](#bitcoin-fibres-cross-compilation-from-ubuntu-1804)
- [Running on Docker](#running-on-docker)

<!-- markdown-toc end -->

## Blocksat Receiver

After installing the Blockstream Satellite receiver, a few receiver applications
become available in the system. The two main applications are named
`blocksat-rx-gui` and `blocksat-rx`. These run the full receiver, with and
without the GUI, respectively. The other applications are explained later in
this guide.

### GUI Mode

In order to launch the receiver in GUI mode, run:

```
blocksat-rx-gui -f [freq_in_hz]
```

`freq_in_hz` is the frequency parameter, **specified in units of Hz**.

See the
[[Antenna Alignment guide|Antenna-Alignment#5-run-the-blockstream-satellite-receiver]]
for the computation of the frequency parameter.

**Example:**

```
blocksat-rx-gui -f 1276150000
```

You can see a full list of optional parameter using the help:
```
blocksat-rx-gui -h
```

### Console-only Mode

In order to run the lighter receiver that does not provide any GUI (only console
logs), execute:

```
blocksat-rx -f [freq_in_hz]
```

**Example:**

```
blocksat-rx -f 1276150000
```

### <a name="scan_mode"></a> Frequency Scan Mode

The above frequency passed as argument `-f` to the receiver application
corresponds to the nominal (the ideal) frequency for your receiver. However, in
practice, the LNB deviates and does not place the satellite signal in this exact
frequency. This behavior is perfectly acceptable and is solved by the frequency
correction algorithm that runs in the Blockstream Satellite receiver, which can
correct up to an error of approximately `+- 200` kHz.

However, depending on the quality of your LNB, it is possible that the error
exceeds the correctable range. In this case, in order to find the satellite
signal during the receiver initialization, you should run in **scan mode**. This
will sweep a wider range of frequencies and stop as soon as the Blockstream
Satellite signal is found. By default, this procedure can take up to a bit more
than a minute, but will likely complete earlier, depending on the magnitude of
the frequency error introduced by your hardware. Also, by default it sweeps a
range of approximately `3.5` MHz around the nominal frequency.

To run in scan mode, use the `-s` flag in either the `blocksat-rx-gui`,
`blocksat-rx` or `blocksat-rx-lower` (see below) application:

```
blocksat-rx -f 1276150000 -s
```

If the specs of your LNB guarantee an error/stability that is less than `+- 1.75
MHz` (check the specification for “Stability” or “L.O. Stability”), then you can
configure a narrower search range to ensure a faster scan. For example:

```
blocksat-rx -f 1276150000 -s -n 4
```

Argument `-n` above determines the number of scan iterations. In this
case, it is reduced from 8 (default value) to 4, so that a range of
approximately `1.75` MHz (`+- 0.875` MHz) is scanned.

For more options, check the help:

```
blocksat-rx -h
```

### <a name="split_mode"></a> Split Receiver Mode

The split receiver mode is intended to support the case where one computer (SDR
host) is connected to the SDR/LNB/dish and the data is ultimately supposed to be
processed at another host. This can be useful when, due to space and cabling
limitations, it is preferable to use a small form factor computer connected to
the antenna.

In this mode, the receiver stack is split between the SDR host and the PC. The
SDR host implements the lower part of the stack, namely the layer that is closer
to the physical medium. The other host, then, implements the upper part of the
stack and delivers the data to the Bitcoin FIBRE application. They communicate
to each other via TCP/IP.

To use this setup, first, in the SDR host, run:
```
blocksat-rx-lower -f [freq_in_hz] -i [IP] -p [Port]
```
where `[ip]` should be set to the IP address of the local
network interface and port is the TCP port to be used.

**NOTE**:

> 1. The `blocksat-rx-lower` application behaves as TCP server, so it should be
> executed first.
> 2. In case multiple network interfaces are used in the SDR host, make sure to
> use the IP address of the interface that is in the same network of the PC.

Then, in the PC, run:
```
blocksat-rx-upper -i [Server IP] -p [Server Port]
```
where `[Server IP]` and `[Server Port]` are the ones that were used for the
`blocksat-rx-lower` application (i.e. the TCP server address/port).

**NOTE**:
> 1. The upper Rx behaves as client to the TCP server opened in the lower Rx.
> 2. The receive data flow streamed from the SDR host to the PC requires around
> 10 to 12 Mbps.

**Example:**

SDR host:
```
blocksat-rx-lower -f 1276150000 -i 10.0.0.1 -p 5201
```

PC:
```
blocksat-rx-upper -i 10.0.0.1 -p 5201
```

**GUI Mode:**

There are also Rx Lower and Rx Upper applications featuring a real-time GUI for
debugging and monitoring. These are named with `-gui` suffix. Following the
above example, the GUI applications would be launched similarly by:

SDR host:
```
blocksat-rx-lower-gui -f 1276150000 -i 10.0.0.1 -p 5201
```

PC:
```
blocksat-rx-upper-gui -i 10.0.0.1 -p 5201
```

## Bitcoin FIBRE

In case you don't have Bitcoin FIBRE installed, do so before proceeding. Make
sure to use [the master
branch](https://github.com/bitcoinfibre/bitcoinfibre/tree/master), which is the
one currently being used by the Blockstream Satellite transmitter.

For more information about Bitcoin FIBRE, refer to:

>Bitcoin FIBRE: http://bitcoinfibre.org

Build instructions can be found
[here](https://github.com/bitcoinfibre/bitcoinfibre/tree/master/doc#building).

Note that the Blockstream Satellite receiver feeds received data into an output
named pipe that is supposed to be read by the Bitcoin FIBRE application. Hence,
you need to point FIBRE to the named pipe file accordingly. You can start
`bitcoind` with the following parameters:

```
bitcoind -fecreaddevice=/tmp/blocksat/bitcoinfibre
```

> **NOTE 1:** The Blockstream Satellite receiver will create the
> `/tmp/blocksat/bitcoinfibre` file.

> **NOTE 2:** Bitcoin Fibre uses the same `bitcoin.conf` configuration file as
> Bitcoin Core. Configure as needed.

## Satellite API

Example Python applications for interaction with the Satellite API are available
in the `api/examples` directory. Please refer to the [documentation
there](https://github.com/Blockstream/satellite/tree/master/api/examples).

For more information regarding the Satellite API, please visit
[blockstream.com/satellite-api](https://blockstream.com/satellite-api/) or the
documentation in the [`api` directory](api/).

## Running on Raspberry Pi

Blockstream Satellite v1.4.0 or later is confirmed to work with Raspberry Pi 3
B+ using Ubuntu MATE 18.04.02 for 64-bit architecture. To install on Raspberry,
proceed with the following steps:

1. Download [Ubuntu MATE Bionic for aarch64
   (ARMv8)](https://ubuntu-mate.org/download/).
2. Flash the Ubuntu MATE OS into your microSD card. You can use a tool such as
   [balenaEtcher](https://www.balena.io/etcher/).
3. Run Raspberry Pi and install Blockstream Satellite there as usual. Follow the
   [binary package installation instructions for Ubuntu](#from-binary-packages).
4. Compile bitcoin FIBRE for Raspberry Pi. You can compile natively on Raspberry
   Pi or cross-compile (recommended). Assuming the latter, first [cross-compile the dependencies](https://github.com/bitcoinfibre/bitcoinfibre/blob/master/depends/README.md),
   then [cross-compile the main apps](https://github.com/bitcoinfibre/bitcoinfibre/blob/master/doc/build-unix.md#arm-cross-compilation).
5. Ship the cross-compiled bitcoin FIBRE applications to Raspberry Pi.
6. Run `blocksat-rx` and `bitcoin` as usual.

> NOTE: we recommend running the non-GUI (`blocksat-rx`) application, due to CPU
> limitations. You can use the GUI app (`blocksat-rx-gui`) for pointing the
> dish, but once pointed, you should switch to `blocksat-rx`.

### Bitcoin FIBRE's cross-compilation from Ubuntu 18.04

The commands in the sequel can be used for bitcoin FIBRE's cross-compilation
from an Ubuntu 18.04 x86 (`amd64`) machine, targeting the Raspberry Pi's 3 B+
64-bit processor armv8 (`aarch64`).

First, install all build requirements:
```
sudo apt-get install build-essential libtool autotools-dev automake pkg-config bsdmainutils python3
```

Next, install the `aarch64` toolchain:
```
sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu binutils-aarch64-linux-gnu
```

Then, from `bitcoinfibre`'s root folder, run:
```
cd depends
make HOST=aarch64-linux-gnu NO_QT=1
cd ..
./autogen.sh
./configure --prefix=$PWD/depends/aarch64-linux-gnu --enable-glibc-back-compat --enable-reduce-exports LDFLAGS=-static-libstdc++
make CXXFLAGS='-pipe -O2 -fvisibility=hidden -DLINUX_ARM -DHAVE_ARM_NEON_H -DGF256_TRY_NEON'
```

Finally, ship the built applications such as `src/bitcoind` and
`src/bitcoin-cli` to Raspberry Pi.

## Running on Docker

From the root folder of the `satellite` repository, build the Docker image:

```
docker build . -t blocksat
```

> The Docker image is based on an Ubuntu bionic and installs blocksat directly
> from binary packages.

Next, run the container:
```
docker run --rm --privileged -v /dev/bus/usb:/dev/bus/usb -it blocksat
```

Note **privileged mode** is used in order to allow the container to access the
RTL-SDR USB device of the host.

> On a Mac OSX host, you will need to set up a
> [docker-machine](https://docs.docker.com/machine/) in order share the SDR USB
> device. Once this docker-machine is active, you can share the USB device via
> the settings of the [machine
> driver](https://docs.docker.com/machine/drivers/). Then, run the above `docker
> run` command normally.

Once inside the container, run `blocksat-rx` as usual.

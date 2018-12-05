## Run Bitcoin FIBRE

The Blockstream Satellite receiver feeds received data into an output named pipe
that is supposed to be read by the Bitcoin FIBRE application. In case you don't
have Bitcoin FIBRE installed, do so before proceeding:

>Bitcoin FIBRE: http://bitcoinfibre.org

Bitcoin Fibre uses the same `bitcoin.conf` configuration file as Bitcoin Core.
Configure as needed and start `bitcoind` with the following parameters after the
receiver (above) is running:

```
./bitcoind -fecreaddevice=/tmp/blocksat/bitcoinfibre
```

**NOTE:** The Blockstream Satellite receiver will create the
`/tmp/blocksat/bitcoinfibre` file.

## Run the Receiver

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

### Non-GUI Mode

In order to run the lighter receiver that does not provide any GUI (only console
logs), execute:

```
blocksat-rx -f [freq_in_hz]
```

**Example:**

```
blocksat-rx -f 1276150000
```

## <a name="scan_mode"></a> Frequency Scan Mode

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

## <a name="split_mode"></a> Split Receiver Mode (Using Raspberry Pi)

The split receiver mode is intended to support the case where a Raspberry Pi or
any small form factor computer is connected to the LNB/dish and the data is
ultimately supposed to be processed at another PC. This can be useful when, due
to space and cabling limitations, it is preferable to use a small form factor
computer connected to the antenna.

<img src="img/split_rx.png" width="80%"/>

In this mode, the receiver stack is split between the Raspberry Pi and the
PC. The Raspberry Pi implements the lower part of the stack, namely the layer
that is closer to the physical medium. The PC, then, implements the upper part
of the stack and delivers the data to the Bitcoin FIBRE application. They
communicate to each other via TCP/IP.

To use this setup, first, in the Raspberry Pi, run:
```
blocksat-rx-lower -f [freq_in_hz] -i [IP] -p [Port]
```
where `[ip]` should be set to the IP address of the local (Raspberry Pi's)
network interface and port is the TCP port to be used.

**NOTE**:

> 1. The `blocksat-rx-lower` application behaves as TCP server, so it should be
> executed first.
> 2. In case multiple network interfaces are used in the Raspberry Pi, make sure
> to use the IP address of the interface that is in the same network of the PC.

Then, in the PC, run:
```
blocksat-rx-upper -i [Server IP] -p [Server Port]
```
where `[Server IP]` and `[Server Port]` are the ones that were used for the
`blocksat-rx-lower` application (i.e. the TCP server address/port).

**NOTE**:
> 1. The upper Rx behaves as client to the TCP server opened in the lower Rx.
> 2. The receive data flow streamed from the Raspberry Pi to the PC requires
> around 10 to 12 Mbps.

**Example:**

Raspberry PI:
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

Raspberry PI:
```
blocksat-rx-lower-gui -f 1276150000 -i 10.0.0.1 -p 5201
```

PC:
```
blocksat-rx-upper-gui -i 10.0.0.1 -p 5201
```


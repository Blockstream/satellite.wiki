## Run the Receiver

First change to the root directory. Then run one of the two receiver
applications, either the one that launches a graphical user interface
(GUI) or the lighter terminal-only application.

### GUI Mode

```
./rx_gui.py -f [freq_in_hz]
```

`freq_in_hz` is the frequency parameter, **specified in units of Hz**..

See the
[[Antenna Alignment guide|Antenna-Alignment#5-run-the-blockstream-satellite-receiver]]
for the computation of the frequency parameter.

**Example:**

```
./rx_gui.py -f 1276150000
```

You can see a full list of optional parameter using the help:
```
./rx_gui.py -h
```

### Non-GUI Mode

You can also run a lighter receiver that does not provide any GUI (only console
logs). This aplication is named `rx.py`. Run it similarly by:

```
./rx.py -f [freq_in_hz]
```

## <a name="scan_mode"></a> Frequency Scan Mode

The above frequency passed as argument `-f` to the receiver application
corresponds to the nominal (the ideal) frequency for your receiver. However, in
practice, the LNB deviates and does not place the satellite signal in this exact
frequency. This behavior is perfectly acceptable and is solved by the frequency
correction algorithm that runs in the Blockstream Satellite receiver, which can
correct up to an error of approximately `+- 150` kHz.

However, depending on the quality of your LNB, it is possible that the error
exceeds the correctable range. In this case, you should run the receiver in
**scan mode**. This will first sweep a wider range of frequencies and then pick
a suitable frequency to start receiving on. By default, this procedure takes 3
minutes during the receiver startup and sweeps a range of approximately `3` MHz
around the nominal frequency. To do that, use the `-s` flag in either the
`rx_gui.py` or `rx.py` application:

```
./rx.py -f 1276150000 -s
```

If the specs of your LNB guarantee an error/stability that is less than `+- 1.5
MHz` (check the specification for “Stability” or “L.O. Stability”), then you can
configure a narrower search range to ensure a faster scan. For example:

```
./rx.py -f 1276150000 -s -n 10
```

Argument `-n` above determines the number of scan iterations. In this case, it
is reduced from 20 (default value) to 10, so that a range of approximately `1.5`
MHz (`+- 0.75` Mhz) is scanned.

For more options, check the help:

```
./rx.py -h
```

## Run Bitcoin FIBRE

Bitcoin Fibre uses the same `bitcoin.conf` configuration file as Bitcoin Core.
Configure as needed and start `bitcoind` with the following parameters after the
receiver (above) is running:

```
./bitcoind -fecreaddevice=/tmp/async_rx
```

**NOTE:**
The Blockstream Satellite receiver will create the `/tmp/async_rx` file.


## Run the Receiver

First change to the root directory. Then run one of the two receiver
applications, either the one that launches a graphical user interface
(GUI) or the lighter terminal-only application.

### GUI Mode

```
./rx_gui.py -f [freq_in_hz] -g [gain]
```
### Non-GUI Mode

```
./rx.py -f [freq_in_hz] -g [gain]
```

**Parameters:**

- `freq_in_hz`: the frequency parameter, **specified in units of Hz**.
- `gain`: the gain value **between 0 and 50**.

See the
[[Antenna Alignment guide|Antenna-Alignment#5-run-the-blockstream-satellite-receiver]]
for the computation of the frequency parameter.

**Example:**

```
./rx.py -f 1276150000 -g 40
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


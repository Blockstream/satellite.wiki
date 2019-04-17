Aligning a satellite antenna is a precise procedure. Remember that the
satellites are over 35,000 km (22,000 mi) away. A tenth of a degree of error
will miss the satellite by more than 3500 km.

## Table of Contents

- [1. Ideal Mounting Location](#1-ideal-mounting-location)
- [2. Mount the Antenna](#2-mount-the-antenna)
- [3. Prepare to Locate the Blockstream Satellite Signal](#3-prepare-to-locate-the-blockstream-satellite-signal)
- [4. Connect the Equipment](#4-connect-the-equipment)
- [5. Compute the receiver frequency](#5-compute-the-receiver-frequency)
- [6. Search for the Blockstream Satellite Signal](#6-search-for-the-blockstream-satellite-signal)
- [7. Next Steps](#7-next-steps)

## 1.Ideal Mounting Location

Before mounting your satellite dish, it is important to consider the antenna
alignment angles required for your specific location of interest. To obtain
these, first use the tool below, available within Blockstream's coverage page:

[Dish Alignment Tool](https://blockstream.com/satellite/#satellite-resources)

After entering your address or latitude/longitude, this tool will give you three
parameters, azimuth, elevation and polarization angles, explained next.

> ### Azimuth
>
> The azimuth is the side to side adjustment angle of your antenna. If you think
> of the antenna fixed within a vertical plane and loose such that it can be
> rotated from side to side, the azimuth determines the direction to which it
> points after being rotated. 0 degrees refers to North, 90 degrees points to
> East, 180 degrees to South and 270 degrees to West.

> ### Elevation
>
> The elevation is the up and down adjustment of your antenna. The antenna
> aiming tool provides the number of degrees above the horizon to which your
> antenna must point. 0 degrees represents pointing at the horizon and 90
> degrees is pointing straight up.

> ### Polarity
>
> The polarization parameter is how many degrees your LNB will need to be
> rotated. Many LNBs will provide a scale of degrees to assist in setting the
> LNB skew.

Once you have your azimuth, elevation, and polarization, you can identify the
general direction your antenna must point. Use a compass or smartphone app to
visually check the direction. Ensure that there are no obstacles such as trees
or buildings in the path between your antenna location and the area of the sky
that your antenna will point. It is important that you have clear line of sight
to that area of the sky.

**NOTE:** There are many useful smartphone apps available for Android and iOS
that will aid in pointing your antenna. Some even have augmented reality
features that allow you to see the satellite in the sky so that you can ensure
you have good line of sight. We advise to use such apps, as they can be quite
helpful.

**IMPORTANT:** If using a compass app on a smartphone, make sure to configure
the app such that it displays "true north", instead of the "magnetic north".

## 2. Mount the Antenna

Now that you have verified you have clear line of sight, it is time to mount
your antenna. Install the satellite antenna according to the directions
accompanying it, or have it done professionally.

If you install it yourself, proceed with the following steps:

1. Certify that the pole on which the dish is mounted is completely level.
2. Set the elevation of the antenna to the parameter provided by the antenna
aiming tool (above). Remember this is the up and down angle. Many antennas will
have an elevation scale on the back of the dish that you can use to set the
approximate elevation.
3. Set the LNB polarization to the parameter provided by the antenna aiming
tool. This involves rotating the LNB. There is typically a polarization rotation
scale on the LNB or the LNB mounting bracket.

## 3. Prepare to Locate the Blockstream Satellite Signal

To locate the Blockstream Satellite signal and perform fine adjustments to your
antenna alignment, you will need:

- Computer connected to an SDR interface and with both GNU Radio and Blockstream
  Satellite Receiver installed.
- LNB power supply with electricity to power it.
- Coax cable to connect LNB to LNB power supply.
- Cable/adapters to connect the SDR to the LNB power supply. If using an RTL-SDR
that has SMA output and a power supply with F female connector in the input (the
most typical case), use a cable that has SMA male on one end and F male on the
other, or use a normal SMA cable (male on both ends) together with an SMA female
to F male adapter.

**NOTE:** This process is more easily performed with a laptop than can be
watched while moving the antenna. If you are not able to have a computer at the
antenna site, you’ll need two people: one to move the antenna and one to monitor
the laptop.

## 4. Connect the Equipment

1. With power disconnected from the LNB power supply, connect the SDR to the
**non-powered** port on the LNB power supply.

**IMPORTANT**: Do NOT connect the powered port of the LNB power supply to the
SDR interface. Permanent damage may occur to your SDR and/or your computer.

2. Connect the **powered** port of the LNB power supply to the LNB using coaxial
cable.

3. Turn the LNB power supply on.

>NOTE: If using a power injector designed for "Single Wire Multiswitch" (SWM)
>systems, the ports are typically labeled as follows. The **non-powered** port
>is labeled as “Signal to IRD”, which means "signal to integrated
>receiver/decoder". This is the port that should be connected to the
>RTL-SDR. The **powered** port, in turn, is labeled “Signal to SWM”. This is the
>port that should be connected to the LNB.

## 5. Compute the receiver frequency

You are almost ready to run the receiver. The only missing step is to compute
the frequency to be passed as argument to the receiver application.

The frequency parameter is computed based on the frequency of the satellite
covering your location and the frequency of your LNB's local oscillator (LO)
frequency, so it is specific to your setup.  In particular, it is given by the
difference between the two frequencies, as follows:

```
frequency_parameter = your_satellite_frequency - your_lnb_lo_frequency
```

To find your satellite's frequency, first go to
[blockstream.com/satellite](https://blockstream.com/satellite/#satellite_network-coverage)
and understand which one is your satellite (covering your location). You should
see the frequency listed in MHz. Then adjust for your LNB LO frequency.

For example, if your LNB has an LO frequency of 10750 MHz and you're connecting
to Eutelsat 113 at 12026.15 MHz, the frequency parameter becomes 1276.15 MHz,
that is:

```
12026.15 - 10750.00 = 1276.15 MHz.
   ^            ^          ^
   ^            ^          ^
sat_freq - lnb_freq = freq_param
```

The following table summarizes the frequencies that are required for the SDR
when considering the typical LNB LO frequencies:

|       LO Frequency |   5.15 GHz |   9.75 GHz |  10.60 GHz |  10.75 GHz |
| ------------------ | ---------- | ---------- | ---------- | ---------- |
|          Galaxy 18 |            |            | 1422850000 | 1272850000 |
|       Eutelsat 113 |            |            | 1426150000 | 1276150000 |
| Telstar 11N Africa |            | 1726750000 |            |            |
| Telstar 11N Europe |            | 1754020000 |            |            |
|        Telstar 18V | 1092500000 |            |            |            |

The above frequencies are within the following frequency bands:

|       LO Frequency |   5.15 GHz |   9.75 GHz |  10.60 GHz |  10.75 GHz |
| ------------------ | ---------- | ---------- | ---------- | ---------- |
|               Band |          C |     Ku Low |    Ku High |    Ku High |


### Run the Receiver application (GUI mode)

Assuming you have built and installed the receiver as described in the
**[[installation section|Satellite-Receiver-Software-Installation]]**, now you
can run:

```
blocksat-rx-gui -f [freq_in_hz] -g [gain]
```

<a name="rx_parameters"></a> **Parameters:**

- `freq_in_hz`: the frequency parameter, **specified in units of Hz**. That is,
in the previous example where the computed frequency was 1276.15 MHz, the
parameter would be specified as 1276150000 Hz.
- `gain`: the gain parameter is a value between 0 and 50. Higher gain values may
be required for long cable runs or LNBs with weak output. Some experimentation
may be required to identify the best value for your application, explained
later.

**Example:**

```
blocksat-rx-gui -f 1276150000 -g 40
```

### Possible Issues

- Ensure that your `PYTHONPATH` environment variable is set to the installed
location of `gr-framers` and `gr-blocksat`. Usually
`/usr/local/lib64/python2.7/site-packages` on RedHat/Fedora or
`/usr/local/lib64/python2.7/dist-packages` on Ubuntu.
- Ensure your `LD_LIBRARY_PATH` environment variable is set. Typically
`/usr/local/lib64`.

## 6. Search for the Blockstream Satellite Signal

1. After running `blocksat-rx-gui` according to the above guidelines, click on the
   `Freq. Sync` tab in the GUI.

2. Keep the elevation angle fixed and very slowly move the antenna side to side
   (vary the azimuth angle), until you begin to see a pattern that looks like
   this:

![Spectrum Found](img/spectrum_found_bpsk.png?raw=true "Spectrum Found")

Notice in the spectrum plot that some energy is appearing within the range of
frequencies that is under observation. Ideally you would see the prominent
energy as a flat level spanning a frequency band (in the horizontal axis) of
approximately 250 kHz, which corresponds to Blockstream Satellite's nominal
system bandwidth.

**Still not found?** Try adjusting the elevation.

>If after moving your antenna left and right across a wide range of azimuth over
>which you expect to see the signal you find that you still need to adjust your
>elevation, increase your elevation by 1 degree. Then, sweep the antenna left
>and right through a wide azimuth range again. You may need to repeat this
>increasing by several degrees and decreasing by several degrees of elevation
>before you are able to find the signal.

**REMEMBER:**

>Even though a single degree may seem like a minuscule movement, each degree is
>tens of thousands of kilometers over the 36,000 kilometers to geosynchronous
>orbit.

3. Once the satellite signal is observed by the receiver, the latter applies a
   coarse frequency correction to center the signal energy around the nominal
   frequency. In the spectrum plot, this translates into the spectrum being
   centralized (around 0 Hz):

![Coarse Frequency Correction](img/spectrum_found_freq_corrected_bpsk.png?raw=true "Coarse Frequency Correction")

You can also get frequency correction information from the console logs, which
will display a message following the pattern that follows:

```
--------------------------------------------------------------------------------
[Timestamp] Carrier Frequency Offset: xxx kHz (CORRECTED)
--------------------------------------------------------------------------------
```

**NOTE**

> If you successfully see the flat 200 kHz signal band, but you don't see it
> being centralized as above, you can try running in "scan mode". To do so, just
> relaunch the application using the `-s` flag. For example, run:
>
>    `blocksat-rx-gui -f 1276150000 -g 40 -s`

4. Once you have located the signal and frequency correction is operating
   successfully, switch to the `Frame Sync` tab in the GUI. In particular,
   observe the plot entitled **"Frame Timing Metric"**. You should expect to see
   a clear peak there, as follows:

![Frame Timing Metric](img/frame_sync_found_timing_metric_bpsk.png?raw=true "Frame Timing Metric")

The peak should be strong and, importantly, it should remain in place. It can be
in any position, but it must remain in the same position for the system to be
reliable.

If a steady peak has indeed been achieved, it is very likely that your receiver
has acquired the so-called "frame synchronization" state. Have a look at the
logs in the terminal. You should see the following message:

```
##########################################
-- Frame synchronization acquired
```

Furthermore, at this point, the following message is expected to be printed
periodically in the console:

```
--------------------------------------------------------------------------------
[Timestamp] Frame Timing => LOCKED	 Timing Indicator: STRONG
--------------------------------------------------------------------------------
```

If frame synchronization is not yet acquired, subtly adjust the azimuth,
elevation and/or rotation of your LNB until you achieve improvements.

5. Now switch to the `Phase Sync` page. You should see a constellation composed
by two clouds of points, one close to "-1" and the other close to "+1". The more
compact the point clouds are, the better your signal quality:

![Constellation Diagram](img/costas_loop_syms_found_bpsk.png?raw=true "Constellation")

The higher the SNR, the more concentrated the clouds are. Hence, the next step
is to try to optimize the SNR.

To do so, first go back to `Freq. Sync` tab in the GUI. Prepare to keep an eye
on the Blockstream Satellite signal (the 250 KHz flat level) while concurrently
observing the SNR measurements displayed in the console. Then, make very gentle
changes to elevation, azimuth and/or LNB skew. You should look for the logs in
the console as the ones below. Try to get the best SNR value you can.

```
[Timestamp] SNR [================                        ] 7.4401 dB
[Timestamp] SNR [================                        ] 7.5041 dB
[Timestamp] SNR [================                        ] 7.3762 dB
[Timestamp] SNR [================                        ] 7.3644 dB
[Timestamp] SNR [================                        ] 7.4068 dB
```

6. Lastly, with the antenna fixed, we recommend performing some quick
experiments with the gain parameter of the receiver. This is a command line
argument to the receiver application. Try different values between 0 and 50 and
see if the SNR improves, for example:

```
# Attempt 1
blocksat-rx-gui --freq 1276150000 --gain 35

# Attempt 2
blocksat-rx-gui --freq 1276150000 --gain 45
```

## 7. Next Steps

Well done. Your receiver is properly set-up and you are now ready to run the
Bitcoin FIBRE application receiving data via the Blockstream Satellite Network.

For your satellite receiver, you have two options now:

1. Continue running in GUI mode, namely the above `blocksat-rx-gui` application.
2. Run the lean non-GUI receiver application, that is `blocksat-rx`.

See the [[Running the System|Running-The-System]] guide.

## 8. Learn More

In case you are interested in learning more about technical aspects of the
receiver and particularly understanding the performance metrics that are
displayed in the GUI, please visit the
[[Understanding the GUI|Understanding-the-GUI]] guide in this wiki.


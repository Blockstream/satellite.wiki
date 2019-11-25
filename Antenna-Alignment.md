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

![Hardware Connections](img/hardware_connections.png?raw=true "Hardware Connections")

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

The frequency parameter depends on the frequency of the satellite covering your
location and the frequency of your LNB's local oscillator (LO) frequency, so it
is specific to your setup. Also, the computation differs slightly for C band and
Ku band.

For Ku band (either high or low), the frequency parameter is computed as
follows:

```
frequency_parameter_ku = satellite_frequency - lnb_lo_frequency
```

Meanwhile, for C band, it is computed as:

```
frequency_parameter_c = lnb_lo_frequency - satellite_frequency
```

To find your satellite's frequency, first go to
[blockstream.com/satellite](https://blockstream.com/satellite/#satellite_network-coverage)
and check which one is your satellite (covering your location). Then, find the
frequency and the corresponding band of the satellite in the table that follows.

| Satellite          | Band    | Frequency    |
|--------------------|---------|--------------|
| Galaxy 18          | Ku High | 12016.92 MHz |
| Eutelsat 113       | Ku High | 12026.15 MHz |
| Telstar 11N Africa | Ku Low  | 11476.75 MHz |
| Telstar 11N Europe | Ku Low  | 11504.02 MHz |
| Telstar 18V        | C       | 4057.5 MHz   |

For the LNB's LO frequency, check the product's information. The typical LNB LO
frequencies for the bands of interest are summarized below:

|       LO Frequency |   5.15 GHz |   9.75 GHz |  10.60 GHz |  10.75 GHz |
| ------------------ | ---------- | ---------- | ---------- | ---------- |
|               Band |          C |     Ku Low |    Ku High |    Ku High |

Now, pick the correct formula for your signal band and compute the
parameter. For example, if your LNB has an LO frequency of 10750 MHz and you're
connecting to Eutelsat 113 at 12026.15 MHz (Ku high band), the frequency
parameter becomes 1,276,150,000 Hz, that is:

```
1,276,150,000 Hz       = 12,026,150,000 Hz   - 10,750,000,000 Hz
   ^                          ^                     ^
   ^                          ^                     ^
frequency_parameter_ku = satellite_frequency - lnb_lo_frequency
```

> NOTE: the blocksat receiver application expects the frequency parameter in Hz.

The following table summarizes the frequencies (in Hz) that are required when
launching the blocksat receiver application, considering the typical LNB LO
frequencies:

|       LO Frequency |   5.15 GHz |   9.75 GHz |  10.60 GHz |  10.75 GHz |
| ------------------ | ---------- | ---------- | ---------- | ---------- |
|          Galaxy 18 |            |            | 1416920000 | 1266920000 |
|       Eutelsat 113 |            |            | 1426150000 | 1276150000 |
| Telstar 11N Africa |            | 1726750000 |            |            |
| Telstar 11N Europe |            | 1754020000 |            |            |
|        Telstar 18V | 1092500000 |            |            |            |

## 6. Search for the Blockstream Satellite Signal

The next step is to run the blocksat receiver aplication. At this point, to
facilitate the antenna alignment, we recommend using the blocksat receiver in
GUI mode. Later on, once the antenna is pointed, you can switch to the
lightweight console-only application. To launch the GUI receiver, run:

```
blocksat-rx-gui -f [freq_in_hz]
```

where `freq_in_hz` is the frequency parameter, **specified as an integer number
in units of Hz**.

**Example:**

```
blocksat-rx-gui -f 1276150000
```

>**Possible Issues**
>
>- Ensure that your `PYTHONPATH` environment variable is set to the installed
>location of `gr-framers` and `gr-blocksat`. Usually
>`/usr/local/lib64/python2.7/site-packages` on RedHat/Fedora or
>`/usr/local/lib64/python2.7/dist-packages` on Ubuntu.
>- Ensure your `LD_LIBRARY_PATH` environment variable is set. Typically
>`/usr/local/lib64`.

1. Once `blocksat-rx-gui` is running, the first objective is to recognize the
   Blockstream Satellite signal band on the plots that are presented in the
   Overview tab of the GUI. Ideally, you would see a flat level spanning a
   frequency band (in the horizontal axis) of approximately 250 kHz, which
   corresponds to Blockstream Satellite's nominal system bandwidth.

2. If you cannot see the signal using your initial pointing parameters, try
   several small adjustments of elevation and azimuth around the angles that
   were given to you by the dish alignment tool. For example, keep the elevation
   angle fixed and very slowly move the antenna side to side (vary the azimuth
   angle). Alternatively, keep azimuth fixed and slowly vary the elevation.

>You can organize the procedure as follows. First change your elevation by 1
>degree. Then, sweep the antenna left and right through a wide azimuth
>range. Repeat this until you are able to find the signal.

**REMEMBER:**

>Even though a single degree may seem like a minuscule movement, each degree
>represents thousands of kilometers over the geosynchronous orbit.

The screenshot below illustrates the signal band visible at both the "Spectrum"
and "Spectrogram" plots of the Overview GUI tab. The signal on the right-hand
side is roughly from 50 kHz to 300 kHz, so it looks like our
signal. Importantly, note that in this case (captured on Eutelsat 113) there is
also a nearby transmission on the left-hand side of the plot. Although by
inspection we can tell that this other signal is not ours, the only way to
really know this is by checking the frame synchronization, which is the next
step.

![Signal visible on Spectrogram](img/overview_page_signal.png?raw=true "Signal visible on Spectrogram")

3. Switch to the `Frame Sync` tab in the GUI. You should expect to see a clear peak
   there, as follows.

![Frame Timing Peak](img/pmf_peak.png?raw=true "Frame Timing Peak")

The peak can be toggling up and down and alternating colors, blue and red. What
is really important is that it is strong and remains steadily in the same
position. It can be in any position within the plot window, but it must remain
in the same position for the system to be reliable.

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

If frame synchronization has not yet been acquired, you can do some
troubleshooting. If you see a clear signal at the Overview tab of the GUI, first
check the frequency offset of the signal. The receiver can correct a frequency
offset within `+- 250 kHz`. If the signal band is centered at a frequency beyond
this range, the options are **1)** to re-launch the receiver with a different
frequency; or **2)** to re-launch the receiver in *scan mode*, specifically by
adding `-s` flag to the `blocksat-rx-gui` command, as follows:

```
blocksat-rx-gui -f 1276150000 -s
```

![High frequency offset seen on Spectrogram](img/overview_page_signal_offset.png?raw=true "High frequency offset seen on Spectrogram")

The scenario of a frequency offset exceeding the correction range is illustrated
in the screenshot above. Note that the signal band is clearly visible. However,
it is centered at approximately `-325 kHz`. Thus, the frequency recovery
algorithm cannot correct the frequency and, as a result, frame synchronization
is not acquired. This situation can also be diagnosed by looking at the
"Freq. Sync" page of the GUI. The goal is to have the "red curve" (spectrum
after frequency correction) centered around the origin of the horizontal axis,
as illustrated below. However, if the signal center frequency is beyond the
correction limit, this won't be the case. As mentioned earlier, either adjust
the frequency parameter of the receiver or re-launch it in scan mode.

![Spectrum Found](img/spectrum_found_bpsk.png?raw=true "Spectrum Found")

Now, if the signal band is clear and centered within `+-250 kHz`, but you still
can't see a peak in the "Frame Sync" page or, correspondingly, you can't get
`Frame synchronization acquired` log in the console, it is possible that you are
seeing the wrong signal or pointed to the wrong satellite. If you see two
similar signal bands, both with an apparent `250 kHz` flat level span, try
adjusting the frequency parameter such that only one of them is "visible" at a
time, based on the spectrum plots of the Overview tab. If that doesn't work,
then it is likely not a signal problem, but rather a satellite problem. Try
adjusting azimuth and/or elevation again to see if you can find a different
satellite near the nominal angles that you got from the dish alignment tool.

**ATTENTION:** In Europe, there is a nearby satellite that transmits a similar
signal band on a similar frequency. Use the above instructions and particularly
the "Frame Sync" tab of the GUI in order to know when pointed correctly.

4. Now that frame synchronization has been acquired, we are mostly done. At this
   point, we can only pursue some improvements to the signal quality.

As a sanity check, switch to the `Phase Sync` page. You should see a
constellation composed by two clouds of points, one close to "-1" and the other
close to "+1". The more compact the point clouds are, the better your signal
quality.

![Constellation Diagram](img/da_phase_rec_syms_bpsk.png?raw=true "Constellation")

To evaluate signal quality, the easiest way is to check the SNR that is being
printed in the console, as below:

```
[Timestamp] SNR [================                        ] 7.4401 dB
[Timestamp] SNR [================                        ] 7.5041 dB
[Timestamp] SNR [================                        ] 7.3762 dB
[Timestamp] SNR [================                        ] 7.3644 dB
[Timestamp] SNR [================                        ] 7.4068 dB
```

Keep an eye on these logs and then make very gentle adjustments to elevation,
azimuth and/or LNB skew. You can try adjusting all three parameters, but the
recommended approach is to try adjusting only one of them at a time. Make a
small change and check whether it has improved the SNR. Try to stop at the
optimal point in all of them.

6. Lastly, with the antenna pointing and LNB polarization fixed, we recommend
performing some quick experiments with the gain parameter of the receiver. This
is a command line argument to the receiver application. Try different values
between 0 and 50 and see if the SNR improves, for example:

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
2. Run the lightweight non-GUI receiver application, that is `blocksat-rx`.

See the [[Running the System|Running-The-System]] guide.

## 8. Learn More

In case you are interested in learning more about technical aspects of the
receiver and particularly understanding the performance metrics that are
displayed in the GUI, please visit the
[[Understanding the GUI|Understanding-the-GUI]] guide in this wiki.


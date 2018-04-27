Aligning a satellite antenna is a precise procedure. Remember that the
satellites are over 35,000 km (22,000 mi) away. A tenth of a degree of error
will miss the satellite by more than 3500 km.

## 1.Ideal Mounting Location

Before mounting your satellite dish, it is important to consider the antenna
alignment angles required for your specific location of interest. To obtain
these, first use the tool below, available within Blockstream's coverage page:

http://blockstream.com/satellite/satellite (click on the satellite dish icon in
the upper right).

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
you have good line of sight.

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
- SMA to F connector cable to connect the SDR to the LNB power supply.

**NOTE:** This process is more easily performed with a laptop than can be
watched while moving the antenna. If you are not able to have a computer at the
antenna, you’ll need two people: one to move the antenna and one to monitor the
laptop.

## 4. Connect the Equipment

1. With power disconnected from the LNB power supply, connect the SDR to the
**non-powered** port on the LNB power supply using the SMA to F connector cable.

**IMPORTANT**: Do NOT connect the powered port of the LNB power supply to the
SDR interface. Permanent damage may occur to your SDR and/or your computer.

2. Connect the **powered** port of the LNB power supply to the LNB using coaxial
cable.

Once you have your azimuth, elevation and polarization skew, you can place your
antenna in the approximate position. You’ll need to use a computer and your SDR
to identify the optimal position for your antenna.

## 5. Run the Blockstream Satellite Receiver

Once the RTL-SDR is connected to the LNB power supply and the powered output of
the LNB power supply is connected to the LNB, you are ready to run the
receiver. The only missing step is to compute the frequency parameter to be
passed as argument to the receiver application.

### <a name="freq_param"></a> Compute the frequency parameter

The frequency parameter is computed based on the frequency of the satellite
covering your location and the frequency of your LNB's local oscillator (LO)
frequency, so it is specific to your setup.  In particular, it is given by the
difference between the two frequencies, as follows:

```
frequency_parameter = your_satellite_frequency - your_lnb_lo_frequency
```

To find your satellite's frequency, first go to
http://blockstream.com/satellite/satellite and understand which one is your
satellite (covering your location). You should see the frequency listed in
MHz. Then adjust for your LNB LO frequency.

For example, if your LNB has an LO frequency of 10750 MHz and you're connecting
to Eutelsat 113 at 12026.15 MHz, the frequency parameter becomes 1276.15 MHz,
that is:

```
12026.15 - 10750.00 = 1276.15 MHz.
   ^            ^          ^
   ^            ^          ^
sat_freq - lnb_freq = freq_param
```

### Run the Receiver application (GUI mode)

Change to the `satellite/grc` directory and run:

```
python rx_gui.py --freq [freq_in_hz] --gain [gain]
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
python rx_gui.py --freq 1276150000 --gain 40
```

### Possible Issues

- Ensure that your `PYTHONPATH` environment variable is set to the installed
location of `gr-framers` and `gr-mods`. Usually
`/usr/local/lib64/python2.7/site-packages` on redhat/fedora or
`/usr/local/lib64/python2.7/dist-packages` on Ubuntu.
- Ensure your `LD_LIBRARY_PATH` environment variable is set. Typically
`/usr/local/lib64`

## 6. Search for Blockstream Satellite Signal

1. After running `rx_gui.py` according to the above guidelines, click on the
   `Freq. Sync` tab in the GUI.

2. Keep the elevation angle fixed and very slowly move the antenna side to side
   (vary the azimuth angle), until you begin to see a pattern that looks like
   this:

![Spectrum Found](img/spectrum_found.png?raw=true "Spectrum Found")

Notice in the spectrum plot (red curve at the top) that some energy is appearing
within the range of frequencies that is under observation. Ideally you would see
the prominent energy as a flat level spanning a frequency band (in the
horizontal axis) of approximately 200 kHz, which corresponds to Blockstream
Satellite's system bandwidth.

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

3. Once the satellite signal energy is observed in the spectrum as above, let
   the receiver operate for a few seconds until the spectrum plot turns into
   something like the following:

![Coarse Frequency Correction](img/spectrum_found_freq_corrected.png?raw=true "Coarse Frequency Correction")

The above result is achieved when the frequency correction module in the
receiver successfully accomplishes its task of removing most of the frequency
error. If you observe carefully, you can see that the spectrum after correction
(red curve) is now reasonably well centralized. You can also get this
information from the console logs, which will display a message following the
pattern that follows:

```
--------------------------------------------------------------------------------
[Timestamp] Carrier Frequency Offset: xxx kHz (CORRECTED)
--------------------------------------------------------------------------------
```

**Frequency still not corrected?**

> Within the same GUI page (Freq Sync) check if the plot labeled "Freq. Offset
> Estimation FFT" shows a peak somewhere, as in the screenshot that follows. It
> has to have a peak, because the coarse frequency offset estimation (shown at
> the bottom left plot) comes from the location of the peak. If a prominent peak
> is not observed there, try gentle changes within your antenna's azimuth or
> elevation. Do so very slowly, as the results in this plot take effect after a
> few seconds of averaging.

![Coarse Frequency Correction FFT](img/frequency_correction_fft_peak.png?raw=true "Frequency Correction FFT")

4. Once you have located the signal and frequency correction is operating
   successfully, switch to the `Frame Sync` tab in the GUI. In particular,
   observe the plot entitled **"Frame Timing Metric"**. You should expect to see
   a clear peak there, as follows:

![Frame Timing Metric](img/frame_sync_found_timing_metric.png?raw=true "Frame Timing Metric")

The peak should be strong and, importantly, it should remain in place. It can be
in any position, but it must remain in the same position for the system to be
reliable.

If a steady peak has indeed been achieved, it is very likely that your receiver
has acquired the so-called "frame synchronization" state. Have a look at the
logs in the terminal. You should see the following message printed:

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

**Optimize:**

Regardless of the case (peak acquired or not) observe the plot labeled
**"Preamble Matched Filter Peak vs. Time"** in the same GUI page. It shows a
peak value that is related to the frame timing metric and, more importantly, it
shows how this peak varies over time. Try to improve it as much as you can while
subtly moving your antenna angles. The higher the peak values, the better.

![PMF Peak vs. Time](img/frame_sync_found_pmf_peak.png?raw=true "PMF Peak vs. Time")

5. Assuming the best performance has already been achieved in the `Frame Sync`
page, switch to the `Phase Sync` page. You should see a constellation of 4 point
clouds. The more compact the point clouds are, the better your signal quality:

![Constellation Diagram](img/costs_loop_syms_found.png?raw=true "Constellation")

6. Everything is good already, but why not push even further? Switch to the
`SNR` page. Try to get the best SNR you can. Again, while attempting very gentle
movements to your antenna, see if you can get the values within the two plots
(the so-called *Modulation Error Ratio*) to improve. If an improvement is
achievable, it will likely be observed in both plots of this page.

![SNR](img/snr_page_static.png?raw=true "SNR")

This can also be achieved by inspecting the console logs. The SNR measurement
corresponding to the upper plot of the above figure is periodically printed in
the console, as follows:

```
[Timestamp] SNR [===================                     ] 8.9559 dB
[Timestamp] SNR [===================                     ] 8.9760 dB
[Timestamp] SNR [===================                     ] 9.0228 dB
[Timestamp] SNR [===================                     ] 9.0793 dB
```

Lastly, we recommend performing some quick experiments with the gain parameter
passed to the script. Try different values between 0 and 50 and see if the SNR
improves, for example:

```
# Attempt 1
python rx_gui.py --freq 1276150000 --gain 35

# Attempt 2
python rx_gui.py --freq 1276150000 --gain 45
```

**NOTE:**

> The peaks in the Frame Sync page are highly dependent on the SNR level. If the
> SNR is optimized, the peaks should be improved too. Double check that.

## 7. Next Steps

Well done. Your receiver is properly set-up and you are now ready to run the
Bitcoin FIBRE application receiving data via the Blockstream Satellite Network.

For your satellite receiver, you have two options now:

1. Continue running in GUI mode, namely the above `rx_gui.py` application
2. Run the lean non-GUI receiver application, that is `rx.py`.

See the [[Running the System|Running-The-System]] guide.

## 8. Learn More

In case you are interested in learning more about technical aspects of the
receiver and particularly understanding the performance metrics that are
displayed in the GUI, please visit the
[[Understanding the GUI|Understanding-the-GUI]] guide in this wiki.


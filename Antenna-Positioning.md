# Dish Alignment

Aligning a satellite antenna is a precise procedure. Remember that the
satellites are over 35,000 km (22,000 mi) away. A tenth of a degree of error
will miss the satellite by more than 3500 km.

## 1.Ideal Mounting Location

Before mounting your satellite antenna, it is important to ensure you find the
ideal mounting location.

To find the ideal location to place your antenna, first use the following tool
to find the correct azimuth and
elevation. http://blockstream.com/satellite/satellite (click on the satellite
dish icon in the upper right).

After entering your address or latitude/longitude, this tool will give you three
parameters:

### Azimuth

The azimuth is the side to side adjustment on your antenna. The antenna aiming
tool will provide the compass heading your dish will need to point.

### Elevation

The elevation is the up and down adjustment of your antenna. The antenna aiming
tool provides the number of degrees above the horizon your antenna must point.
0 degrees represents pointing at the horizon and 90 degrees is pointing straight
up.

### Polarization

The polarization parameter is how many degrees your LNB will need to be
rotated. Many LNBs will provide a scale of degrees to assist in setting the LNB
skew.

Once you have your azimuth, elevation, and polarization, you can identify the
general direction your antenna must point. Using a compass or smartphone,
visually check the general direction your antenna must point. Ensure that there
are no obstacles such as trees or buildings in the path between your antenna
location and the area of the sky that your antenna will point. It is important
that you have clear line of sight to that area of the sky.

>There are many useful smartphone apps available for android and ios that will
>aid in pointing your antenna. Some even have augmented reality features that
>allow you to see the satellite in the sky so that you can ensure you have good
>line of sight.

## 2. Mount Antenna

Now that you have verified you have clear line of sight, it is time to mount
your antenna. Install the satellite antenna according to the directions
accompanying it, or have it done professionally.

If you install it yourself, confirm the following:

Check to be certain the pole the dish is mounted on is completely level. Set the
elevation of the antenna to the parameter provided by the antenna aiming tool
(above). This is the up and down angle. Many antenna will have an elevation
scale on the back of the dish that you can use to set the approximate elevation.

Set the LNB polarization to the parameter provided by the antenna aiming
tool. This involves rotating the LNB. There is typically a polarization
rotation scale on the LNB or the LNB mounting bracket.

## 3. Prepare to Locate the Blockstream Satellite signal

To locate the Blockstream Satellite signal and perform fine adjustment of your
antenna alignment, you will need the following:

- Computer with SDR interface and previously downloaded Blockstream Satellite
  Receiver and GNUradio.
- LNB power supply with electricity to power it.
- Coax cable to connect LNB to LNB power supply.
- SMA to F connector cable to connect the SDR to the LNB power supply.

Note: This process is performed easiest with a laptop than can be watched while
moving the antenna.  If you are not able to have a computer at the antenna,
you’ll need two people: one to move the antenna and one to monitor the laptop.


## 4. Connect equipment

a. With power disconnected from the LNB power supply, connect the SDR to the
non-powered port on the LNB power supply using the SMA to F connector cable.

IMPORTANT: Do NOT connect the powered port of the LNB power supply to the SDR
interface. Permanent damage may occur to your SDR and/or your computer.

b. Connect the powered port of the LNB power supply to the LNB using coaxial
cable.

Once you have your azimuth, elevation, and polarization skew you can place your
antenna in the approximate position. You’ll need to use a computer and your SDR
to identify the optimal position for your antenna.

## 5. Run Blockstream Satellite Receiver

Ensure RTL SDR is connected to the LNB power supply and the powered output of
the LNB power supply is connected to the LNB. Then run:

```
python rx_gui.py --freq 1276150000 --gain 40
```

>Possible Issues:
>
>Ensure that your PYTHONPATH environment variable is set to the installed
>location of gr-framers and gr-mods. Usually
>`/usr/local/lib64/python2.7/site-packages` on redhat/fedora or
>`/usr/local/lib64/python2.7/dist-packages` on ubuntu.
>
>Ensure your `LD_LIBRARY_PATH` environment variable is set. Typically
>`/usr/local/lib64`
>


### Frequency

The frequency should be your satellite's frequency - LNB's LO frequency.

To find your frequency, first go to http://blockstream.com/satellite/satellite
and find your satellite. You should see the frequency listed in MHz.

Then adjust for your LNB LO frequency. For example, if your LNB has an LO
frequency of 10750 MHz and you're connecting to Eutelsat 113 at 12026.15 MHz,
the frequency is 12026.15 - 10750 = 1276.15 MHz.

>Note: When running, the frequency parameter is specified in Hz. So 1276.15 MHz
>would be specified as 1276150000 Hz.

### Gain

The gain parameter is a value between 0 and 50. Higher gain values may be
required for long cable runs or LNBs with weak output. Until we implement signal
to noise ratio measurement, some experimentation may be required to identify the
best value for your application.

## 6. Search for Blockstream Satellite Signal

1. After running `rx_gui.py` (above), click on the `Freq. Sync` tab in the GUI.

2. Very slowly move the antenna side to side (azimuth), until you begin to see a
   pattern that looks like this:

![FLL_IN](img/fll_in.png?raw=true "FLL IN")

>Notice the wide peak that is above the noise floor.

If you increase the average value on the right side of the graph, this peak can
be easier to see, however, you'll have to make slower movements of your antenna
to allow the graph to update.

![FLL_IN Average](img/fll_in_avg.png?raw=true "FLL IN Average")


>If after moving your antenna left and right across a wide range of azimuth over
>which you expect to see the signal, you find that you still need to adjust your
>elevation, increase your elevation by 1 degree, and then sweep the antenna left
>and right through a wide azimuth range again. You may need to repeat this
>increasing by several degrees and decreasing by several degrees of elevation
>before you are able to find the signal.
>
>Remember, even though a single degree may seem like a minuscule movement, each
>degree is tens of thousands of kilometers over the 36,000 kilometers to
>geosynchronous orbit.

## 7. Peak Signal

Once you have located the signal, adjust the azimuth, elevation, and rotation of
your LNB until you the peak is at its maximum. You can confirm you have a good
signal by looking at the `Abs PMF Out` tab and `Costas Sym Out` tab.

The `Abs PMF Out` screen should have one very strong peak and it should remain
in place. It can be in any position, but it must remain in the same position for
the system to be reliable.

![Frame Lock](img/frame_lock.png?raw=true "Frame Lock")

Finally, look at the `Costas Sym Out` tab and you should see a constellation of
4 point clouds. The more compact the point clouds are, the better your signal
quality:

![Constellation Diagram](img/constellation.png?raw=true "Constellation")

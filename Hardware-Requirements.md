To utilize the Blockstream Satellite network, you must have the following
hardware at a minimum. These items are available from resellers around the world
and we are currently working with a vendor to provide complete kits and
components.

Following is a list of all the hardware required:

1. 45cm Ku Band Satellite Dish (antenna)
2. PLL LNB (linear polarization) w/ < = 200kHz LO stability
3. LNB Power Supply
4. LNB Mounting Bracket
5. Software Defined Radio interface
6. Cables, Connectors, and Mounting Hardware

## 1. Minimum 45cm Satellite Dish (bigger is better)

Blockstream Satellite is designed to work with small antennas only 45cm or
larger in diameter. However, a larger antenna is always better. When possible,
we recommend installing an antenna larger than 45cm if one is readily available.
60cm, 90cm, and 1.2m antennas are readily available.

Other than size, the only other requirement is that the antenna will work with
Ku band and higher frequencies.

### Satellite Frequency Bands

Blockstream Satellite operates in Ku band.

>C band:     3.4 GHZ - 4.2 GHz
>
>Ku band: 11.7 GHz to 12.7 GHz
>
>Ka band:  17.7 GHz - 21.2 GHz

You can always use antennas designed for higher frequencies. For example, an
antenna designed for Ka band will work as it is designed for higher frequencies
than Blockstream Satellite which operated in Ku band.

However, a C band antenna will not work as it is designed for frequencies lower
than Ku band.

## 2. PLL LNB (linear polarization)

The type of LNB used is critical. There are 3 parameters of an LNB that must be
met to use Blockstream Satellite:

### LNB Frequency Range.

First you must verify that the Blockstream Satellite coverage in your area
operates within the LNB frequency range. You can check the coverage area and
satellite frequencies on our
[Network Status](http://www.blockstream.com/satellite/satellite) page.

For example, if you are located in North America and are using the Galaxy 18
satellite, your frequency is 12.178 GHz.  Thus an LNB that operates from 11.7
GHz to 12.2 GHz would work. However, if your LNB operates from 10.7 GHz to 11.7
GHz would NOT work.

Note on “Universal” LNB. A Universal LNB supports multiple frequency bands,
however it requires a 22kHz tone to be sent to the LNB to activate the switch.
If the default frequency band (without the 22khz tone) is the same frequency
band that will work for your satellite, a universal LNB should work. However, if
the LNB requires the tone to activate the correct frequency band, then
Blockstream Satellite will not work as it would require an SDR with transmit
capability.

### Linear LNB Polarization

Blockstream Satellite requires a LNB with Linear Polarization. While most Ku
LNBs are linearly polarized, some popular satellite TV services use circular
polarization. A circularly polarized LNB will NOT work with Blockstream
satellite.

If an LNB is described as horizontal or vertical polarization, than it is
linear.

However, if an LNB is described as Right Hand or Left Hand, then it is circular
and will NOT work with Blockstream Satellite.

### LNB L.O. Stability

Blockstream Satellite requires a highly stable LNB. Most LNBs will have a
stability parameter referred to as either “Stability” or “L.O. Stability”
measured in +/- XX kHz or MHz.

Blockstream Satellite requires the LNB have at stability measurement of `<= +/-
200kHz`. Any higher and the system may not operate reliably.

## 3. LNB Power Supply

Most LNBs require anywhere from 13 vdc to 30vdc to be injected on the coaxial
port to power the LNB. As this is a common requirement, many power injectors
exist for this purpose.

Be sure to check the power requirement of your LNB and ensure that your power
injector matches.

## 4. LNB Mounting Bracket

While the dish likely comes with a mounting bracket, you’ll need one designed to
accept a universal LNB. These attach to the feed arm of the antenna and have a
circular ring that will accept a universal LNB.

## 5. Software Defined Radio Interface

There exist many different Software Defined Radio (SDR) interfaces. Currently,
Blockstream Satellite is confirmed to work with an RTL SDR model R820T2.

SDRs other than the RTL may be used, but it must be supported by the GNUradio
project and be able to receive frequencies from 950MHz to 1450MHz. Additional
custom configuration will be required to use non-RTL SDRs.

## 6. Cables, Connectors and Mounting Hardware.

You’ll need to connect your SDR to the LNB power supply. The powered output of
the power supply is then connected to the LNB. You’ll need to ensure that you
have the necessary coaxial cable and connectors to make these interfaces.

Note: Not every RTL SDR has the same interface connector. Some use the SMA
connector and some use MCX. Be sure to order the correct cable and adaptors to
make the necessary connections.

Many antennas will come with mounting hardware, but you may need additional or
different hardware depending on your installation. Check with the antenna
manufacturer for the correct mounting hardware.
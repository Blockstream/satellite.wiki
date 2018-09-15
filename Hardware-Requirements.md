To utilize the Blockstream Satellite network, you must have the following
hardware at a minimum:
1. [45cm Ku band satellite dish (antenna)](#dish)
2. [LNB (linear polarization w/ LO stability <= 200 kHz)](#lnb)
3. [LNB power supply](#power)
4. [LNB mounting bracket](#mount)
5. [Software Defined Radio (SDR) interface](#sdr)
6. [Cables, connectors, and mounting hardware](#cable_conn)

These items are available from resellers around the world and we are currently
working with a vendor to provide complete kits and components.

## <a name="dish"></a> 1. Minimum 45cm Satellite Dish (bigger is better)

Blockstream Satellite is designed to work with small antennas of only 45cm in
diameter.  However, a larger antenna is always better. When possible, we
recommend installing an antenna larger than 45cm if one is readily available.
60cm, 90cm, and 1.2m antennas are readily available.

Other than size, the only additional requirement is that the antenna will work
with Ku band and higher frequencies.

### Satellite Frequency Bands

Blockstream Satellite operates in Ku band.

>C band:     3.4 GHZ - 4.2 GHz
>
>Ku band: 11.7 GHz to 12.7 GHz
>
>Ka band:  17.7 GHz - 21.2 GHz

You can always use antennas designed for higher frequencies. For example, an
antenna designed for Ka band will work, as it is designed for higher frequencies
than the one used by Blockstream Satellite. However, a C band antenna will not
work, as it is designed for frequencies lower than Ku band.

## <a name="lnb"></a> 2. LNB

There are 3 parameters of an LNB that must be met in order to use
Blockstream Satellite:

### Frequency Range

First, you must verify that the frequency range of the LNB encompasses the
frequency of the Blockstream Satellite signal in your coverage area. For
example, if you are located in North America and you are covered by the Galaxy
18 satellite, your Blockstream Satellite frequency is 12.02285 GHz. Thus, an LNB
that operates from 11.7 GHz to 12.2 GHz would work. In contrast, an LNB that
operates from 10.7 GHz to 11.7 GHz would NOT work.

**Note on “Universal” LNB:**

>A Universal LNB, also known as Universal Ku band LNB, is one that supports two
>distinct frequency sub-bands within the Ku band, the so-called "low band" (10.7
>to 11.7 GHz) and "high band" (11.7 to 12.75 GHz). This type of LNB can indeed
>be used in a Blockstream Satellite receiver setup. However, you should be aware
>that in order to switch the sub-band that a Universal LNB operates, a 22 kHz
>tone must be sent to it. Since the setup described in this guide is
>receiver-only, it is not able to generate the 22 kHz tone by itself. In this
>case, a "22 kHz tone generator" is needed and supposed to be placed inline with
>the LNB. Alternatively, in case the default sub-band (low or high) that the
>Universal LNB operates already suits the frequency you need in your coverage
>area, you can use the LNB without a tone generator.

### Polarization

Blockstream Satellite requires an LNB with **Linear Polarization**. While most
Ku band LNBs are linearly polarized, some popular satellite TV services use
circular polarization. A circularly polarized LNB will NOT work with Blockstream
Satellite.

If an LNB is described to feature horizontal or vertical polarization, then it
is linear. In contrast, if an LNB is described as Right Hand or Left Hand
Circular Polarized (RHCP or LHCP), then it is circular and will NOT work with
Blockstream Satellite.

### LO Stability

Most LNBs will have a local oscillator (LO) stability parameter referred to as
“LO stability”, or metrics such as "LO accuracy" and "LO drift". These are
normally specified in +/- XX Hz, kHz or MHz. A stability specification of `<=
+/- 200 kHz` is preferable. However, if you would like (or you need) to use a
less stable LNB, it can also be used. The difference is that, in this case, you
will need to run the system in **Scan Mode**, as described in
[[Running the system|Running-the-System#scan_mode]].

An LNB that relies on a phase-locked loop (PLL) frequency reference is typically
more accurate and stable. Hence, we advise to look for a PLL LNB, instead of a
traditional dielectric oscillator (DRO) LNB.

**Note on LNBF:**

> The feedhorn is the horn antenna that attaches to the LNB. It collects the
> signals reflected by the satellite dish and feeds them into the LNB, towards
> the receiver. The acronym LNBF stands for "LNB with feedhorn" and refers to
> the LNB that already contains an integrated feedhorn. This is the most typical
> nowadays and, for this reason, often the term LNB already refers to LNBF
> implicitly. For convenience, we advise to use an LNBF.

**In Summary:**

You are advised to use a Ku band PLL LNBF with linear polarization and LO
stability ideally within `+- 200 kHz`. The LNB should be suitable for the
frequency of the satellite covering your location and preferably not a Universal
LNB.

## <a name="power"></a>  3. LNB Power Supply

Most LNBs require anywhere from 13 VDC to 30 VDC to be injected on its coaxial
port. Since this is a common requirement, many power injectors exist for this
purpose.

Be sure to check the power requirement of your LNB and ensure that your power
injector matches.

## <a name="mount"></a> 4. LNB Mounting Bracket

While the dish likely comes with a mounting bracket, you’ll need one designed to
accept a universal LNB. These attach to the feed arm of the antenna and have a
circular ring that will accept a universal LNB.

## <a name="sdr"></a>  5. Software Defined Radio Interface

There are many Software Defined Radio (SDR) interfaces in the market today.
Blockstream Satellite is currently confirmed to work with the RTL-SDR model
R820T2. The latter is the SDR that is supported by the receiver codebase.

SDRs other than the RTL-SDR may be used, but only if supported by [GNU
Radio](https://www.gnuradio.org) and if able to receive frequencies from 950 MHz
to 1450 MHz. Note, however, that in this case the Blockstream Satellite
Receiver's source code must be modified to include the given SDR interface.

## <a name="cable_conn"></a>  6. Cables, Connectors and Mounting Hardware.

You’ll need to connect your SDR to a non-powered port on the LNB power
supply. The powered port of the power supply, in turn, will be connected to the
LNB. You’ll need to ensure that you have the necessary coaxial cables and
connectors to make these interfaces.

**Note**: Not every RTL-SDR has the same interface connector. Some use the SMA
connector and some use MCX. Be sure to order the correct cable and adapters to
make the necessary connections.

Many antennas will come with mounting hardware, but you may need additional or
different hardware depending on your installation. Check with the antenna
manufacturer for the correct mounting hardware.

To utilize the Blockstream Satellite network, you must have the following
hardware at a minimum:
1. [Satellite dish (antenna)](#dish)
2. [LNB (linear polarization w/ LO stability <= 200 kHz)](#lnb)
3. [LNB power supply](#power)
4. [LNB mounting bracket](#mount)
5. [Software Defined Radio (SDR) interface](#sdr)
6. [Cables, connectors, and mounting hardware](#cable_conn)

These items are available from resellers around the world and we are currently
working with a vendor to provide complete kits and components.

## <a name="dish"></a> 1. Minimum 45cm/60cm Satellite Dish (bigger is better)

Blockstream Satellite is designed to work with small antennas. In Ku band, it is
expected to work with antennas of only 45cm in diameter, while in C band it is
expected to work with 60cm or higher. However, a larger antenna is always
better. When possible, we recommend installing an antenna larger than the
referred minimum if one is readily available. 60cm, 90cm, and 1.2m antennas are
readily available.

Other than size, the only additional requirement is that the antenna will work
with the frequency band that suits your coverage region.

### Satellite Frequency Bands

Blockstream Satellite operates in Ku high band, Ku low band and C band,
depending on region. Ku high band is used in North America and South America. Ku
low band is used in Africa and Europe. C band is used in Asia-Pacific region.

>C band: 3.7 GHZ - 4.2 GHz
>
>Ku low band: 10.7 to 11.7 GHz
>
>Ku high band: 11.7 to 12.75 GHz

You can always use antennas designed for higher frequencies. For example, an
antenna designed for Ka band will work for Ku bands and C band, as it is
designed for higher frequencies than the ones used by Blockstream
Satellite. However, a C band antenna will not work for Ku bands, as it is
designed for lower frequencies.

The following table summarizes the transmission bands of the satellites we use:

| Satellite          | Band    |
|--------------------|---------|
| Galaxy 18          | Ku High |
| Eutelsat 113       | Ku High |
| Telstar 11N Africa | Ku Low  |
| Telstar 11N Europe | Ku Low  |
| Telstar 18V        | C       |

## <a name="lnb"></a> 2. LNB

There are 3 parameters of an LNB that must be met in order to use
Blockstream Satellite:

### Frequency Range

First, you must verify that the input frequency range of the LNB encompasses the
frequency of the Blockstream Satellite signal in your coverage area. For
example, if you are located in North America and you are covered by the Galaxy
18 satellite, your Blockstream Satellite frequency is 12.01692 GHz. Thus, an LNB
that operates from 11.7 GHz to 12.2 GHz would work. In contrast, an LNB that
operates from 10.7 GHz to 11.7 GHz would NOT work.

**Note on “Universal” LNB:**

>A Universal LNB, also known as Universal Ku band LNB, is an LNB that supports
>both "Ku low" and "Ku high" bands. We recommend using this type of LNB only
>within Ku low band region, that is, within coverage of either Telstar 11N
>Africa or Telstar 11N Europe.
>
>The rationale is that a 22 kHz tone must be sent to the Universal LNB in order
>to switch its sub-band. However, since the setup described in this guide is
>receiver-only, it is not able to generate the 22 kHz tone by itself. Now,
>because the default Ku sub-band of Universal LNBs is typically the low band, it
>is often acceptable to use these within Ku low band region, as the 22 kHz tone
>generator won't be necessary.
>
>In case you do want to switch the sub-band of an Universal LNB in order to use
>it within Ku high band region, you will need to place a 22 kHz tone generator
>inline between the LNB and the power inserter. This is because the tone
>generator uses power from the inserter while delivering the tone directly to
>the LNB.
>
>Such tone generators can be found in the market as pure
>generators. Alternatively, you can get a "satellite finder" device that embeds
>a 22 kHz generator internally. If choosing the latter, it is important to note
>that the satellite finder must be one that can be used inline between the power
>supply and LNB, namely one with signal input (from LNB) and output (towards
>power inserter), i.e. with two connectors. Some finders have just a single
>connector as they are not intended to be used inline.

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
+/- 200 kHz` is preferable for better performance. However, if you would like
(or you need) to use a less stable LNB, it can also be used. The difference is
that, in this case, you will need to run the system in **Scan Mode**, as
described in [[Running the system|Running-the-System#scan_mode]].

An LNB that relies on a phase-locked loop (PLL) frequency reference is typically
more accurate and stable. Hence, we advise to look for a PLL LNB, instead of a
traditional dielectric oscillator (DRO) LNB.

**Note on LNBF:**

> The feedhorn is the horn antenna that attaches to the LNB. It collects the
> signals reflected by the satellite dish and feeds them into the LNB, towards
> the receiver. The acronym LNBF stands for "LNB with feedhorn" and refers to
> the LNB that already contains an integrated feedhorn. This is the most typical
> nowadays and, for this reason, almost always the term LNB already refers to a
> LNBF implicitly. To avoid confusion, we advise to look for an LNBF.

**In Summary:**

You are advised to use a PLL LNBF with linear polarization and LO stability
ideally within `+- 200 kHz` or less. The LNB should be suitable for the
frequency of the satellite covering your location. Also, to avoid the need of a
tone generator, Universal LNBs are not recommended within Ku high band region.

## <a name="power"></a>  3. LNB Power Inserter

Most LNBs require anywhere from 13 VDC to 30 VDC to be injected on its coaxial
port. For TV receivers, it is normally the receiver that provides power to the
LNB directly via the coaxial cable, so you wouldn't see an external power supply
in such setups. However, there are systems that rely on external power injectors
and, for this reason, these can be found easily in the market.

One particular technology that requires a power supply is the one known as
"Single Wire Multiswitch" (SWM). You can look for an SWM power inserter and use
it in your setup.

Just be sure to check the power/voltage requirement of your LNB and ensure that
your power injector matches. Also, note that some LNBs known as "dual
polarization LNBs" use the supplied voltage to switch between polarization
options. For instance, in the case of dual polarization linear LNB, to switch
between horizontal and vertical polarization. Thus, for example, by supplying 13
VDC you have horizontal, while with 18 VDC you have vertical
polarization. Please consider this when pointing your antenna if that is your
case.

## <a name="mount"></a> 4. LNB Mounting Bracket

The dish likely comes with a mounting bracket, but you’ll need one designed to
accept a generic LNB. Also, it is good to have a bracket that is flexible for
rotation of the LNB, so that you can control its "skew". Although all mounting
brackets do allow rotation, some can be limited in the rotation range.

Such mounting brackets attach to the feed arm of the antenna and have a circular
ring that will accept a generic LNB.

## <a name="sdr"></a>  5. Software Defined Radio Interface

There are many Software Defined Radio (SDR) interfaces in the market today.
Blockstream Satellite is currently predominantly used with the RTL-SDR, model
RTL2832U & R820T2, which is a low-cost SDR dongle. This is the SDR interface
that is mostly supported and the one that we recommend.

We recommend specifically an RTL-SDR dongle that features a
temperature-controlled crystal oscillator (TCXO), since this type of oscillator
promotes better frequency stability. There are a few models in the market
featuring TCXO with frequency accuracy within 0.5 ppm to 1.0 ppm.

**IMPORTANT:** For users within the coverage of satellite **Telstar 11N
Europe**, we recommend purchasing an RTL-SDR with **extended tuning range**. The
reason is that the satellite frequency in this area is such that, when using an
LNB for Ku low band (with `9.75` GHz LO), the RTL-SDR needs to be configured
with a frequency that is too close to the maximum supported frequency of the
RTL-SDR model that is recommended for other regions (with the R820T2 tuner). The
extended range RTL-SDR uses another tuner (the E4000), whose frequency range is
more than sufficient to cover the frequency that is necessary for Telstar 11N
Europe.

> NOTE: the extended range RTL-SDR (featuring the E4000 tuner) is **only**
> recommended for the **Telstar 11N Europe** coverage region. This tuner has a
> gap in the range of frequencies that it supports and it turns out that this
> gap encompasses the frequencies that are typically used to receive the
> Blockstream Satellite signal at three other regions: within Galaxy 18 (North
> America), Eutelsat 113 (South America) and Telstar 18V (Asia-Pacific).

In addition to the RTL-SDR, there is also support for USRP SDRs, which is a
higher-cost SDR product family from Ettus Research. Besides, any other SDR
platform supported by [GNU Radio](https://www.gnuradio.org) can be used,
provided that it is able to receive frequencies within roughly the 1 GHz to 2
GHz range. Note, however, that in this case the Receiver's source code must be
modified to include the given SDR interface.

## <a name="cable_conn"></a>  6. Cables, Connectors and Mounting Hardware.

You’ll need to connect your SDR to a non-powered port on the LNB power
supply. The powered port of the power supply, in turn, will be connected to the
LNB. You’ll need to ensure that you have the necessary coaxial cables and
connectors to make these interfaces. The connections are illustrated below:

![Hardware Connections](img/hardware_connections.png?raw=true "Hardware Connections")

**Note**: Not every RTL-SDR has the same interface connector. Some use the SMA
connector and some use MCX. Be sure to order the correct cable and adapters to
make the necessary connections.


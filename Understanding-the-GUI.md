The graphical user interface (GUI) launched by the `blocksat-rx-gui` script is
meant to be used for monitoring and debugging. It has been developed with the
goal of providing comprehensive insights about the performance of your
Blockstream Satellite receiver and to facilitate identification of any eventual
problems in your setup.

The following guide introduces the results that are expected in each of the GUI
pages, as well as an overview of the underlying concepts. The information is
organized in correspondence to the GUI tab labels, as follows:

<a name="toc"></a>
1. [Overview](#overview)
2. [Frame Sync](#frame)
3. [Frequency Synchronization](#freq)
4. [Timing Synchronization](#timing)
5. [Phase Synchronization](#phase)
6. [Decoding](#decoding)
7. [Automatic Gain Control](#agc)

## <a name="overview"></a> 1. Overview

The overview tab presents several metrics and plots of interest in one single
place: the spectrum, the spectrogram, the signal root mean square (RMS) level,
two measurements of *Modulation Error Ratio* (MER), the constellation, the bit
error rate (BER) and frame synchronization state. Some of these metrics are
repeated in other tabs and, correspondingly, detailed later in this guide.

The spectrum and spectrogram plots are especially useful when pointing the
antenna. This is where the user readily sees the signal energy. The Blockstream
Satellite signal spans a bandwidth of 300 kHz, so the signal energy appears as
illustrated in the following animated GIF.

![SNR Page](img/overview_page_bpsk.gif)

The MER measurements indicate the receiver's signal-to-noise ratio (SNR). As the
name suggests, an SNR evaluates the quality of the signal in the presence of
noise. The bigger the value is, the more the signal prevails when compared to
the underlying noise and the easier it is to decode the signal. Hence, during
antenna positioning, you should generally attempt to maximize it.

There are a few mathematical definitions related to SNR and the one specifically
being displayed in this page is more strictly called *Modulation Error Ratio*
(MER). In particular, two MER measurements taken in different positions within
the receiver processing chain are displayed. The first (at the top) corresponds
to the signal in the input to the block that identifies frame boundaries in the
incoming signal (the so-called *frame synchronizer* block). The second (at the
bottom), in turn, is the MER corresponding to the signal in the input to the
decoder.

One important difference between the two MER measurements is that the left-hand
side MER plot is always being displayed, while the right-hand side one (input to
decoder) is only measured once frame boundaries are successfully identified in
the incoming signal. That is, the right-hand side MER is only displayed after
frame synchronization is in **LOCKED** state, as indicated in the bottom left
corner. Hence, if you are still positioning your antenna, you should not expect
to see updates to the MER on the right-hand side until the antenna is picking
the signal reasonably well.

<!-- Another relevant observation is that you should expect the bottom MER values to -->
<!-- be slightly higher than the measurements in the top-most plot. This is because -->
<!-- the MER computed in the input to the decoder benefits from all baseband -->
<!-- processing blocks in the receiver prior to the information decoder. These -->
<!-- blocks, in turn, work very hard to improve signal quality as much as possible -->
<!-- before decoding is attempted. -->

The above animated GIF shows one example of operation. You should generally seek
an SNR around 4 dB or more. Nevertheless, note that higher values are always
preferable. As the SNR gets lower, a consequence is that the bit error rate
(BER) tends to increase. You can monitor the BER in the bottom left corner of
the overview page.

[[Back]](#toc)

## <a name="frame"></a> 2. Frame Synchronization

Frame synchronization consists in the process of finding the boundaries of the
transmitted frames within the received signal. The incoming signal arrives as
continuous radio waves, which are then sampled by your receiver and turned into
a sequence of samples (numbers). The receiver software, then, has to interpret
these numbers and be able to identify where in the sequence lies the start of
each frame transmitted by the Blockstream Satellite network.

This GUI page shows three useful plots. First, the one labeled as "Preamble
Matched Filter Output" (also known as PMF output) corresponds to a mathematical
operation that ideally results in a prominent peak whenever the start of a frame
is being processed. This operation is carried in the complex domain, so that the
result is composed by real and imaginary parts. You can expect to see a peak
with any sign, positive or negative. What really matters is that your antenna is
positioned such that the referred peak ultimately appears. If no peak is being
observed, it means your receiver is not being able to identify any frame within
the incoming signal.

Secondly, the plot labeled "Frame Timing Metric" (top right) is highly related
to the PMF output, but with one subtle difference. The timing metric normalizes
the absolute of the PMF output by the energy of the incoming signal, such that
similar and non-negative peak amplitudes are observed regardless of energy
levels. This metric is what is used by the frame synchronizer module in the
end. Again, you should expect a prominent peak, but this time a necessarily
positive one. Refer to the example that follows.

Lastly, the plot at the bottom part of the window gives a further perspective
related the PMF output. In particular, it plots how the peak of this output
varies over time, spanning a duration corresponding to several consecutive
frames. You should expect to see the peak values oscillating around a similar
value once your antenna is well positioned.

![Frame Sync Page](img/frame_sync_page_bpsk.gif)

[[Back]](#toc)

## <a name="freq"></a> 3. Frequency Synchronization

Frequency synchronization is an essential step for the operation of your
receiver. The essence of the problem is that when two devices attempt to
transmit or receive at a given frequency, each one will do so with a different
frequency error given by hardware properties. Hence, a receiver needs to
estimate its frequency difference relative to the transmitter and correct this
error when attempting to decode the incoming signal.

In this GUI page, the upper plot shows the spectrum of the receive signal before
and after the frequency correction. You should expect the corrected version (in
red below) to be better centralized around the origin (0 Hz). For your
reference, the amount (in Hz) by which the incoming signal is being corrected in
frequency can be seen within the "Freq. Offset Estimation" plot, at the bottom
left corner. Also, the history of estimations taken in the course of the
previous 60 seconds is presented in the bottom right plot. The following
animated GIF presents an example result, where an offset of approximately `-110
kHz` is corrected during the receiver initialization.

![Freq. Sync Page](img/freq_sync_page_bpsk.gif)

[[Back]](#toc)

## <a name="timing"></a> 4. Timing Synchronization

When a transmitter attempts to send information through a digital communications
system, at some point it maps a stream of bits into numbers that are widely
known as "symbols", each carrying one or more bits. For example, with BPSK
modulation each symbol carries a single bit and it is typical to map bit 0 to
number "-1" and bit 1 to number "+1".

When the digital receiver is acquiring the radio waves, it first converts the
analog signal to digital form by sampling the incoming signal, then attempts to
recover the symbols. As explained earlier, the sampling operation results is a
sequence of numbers. However, only a subset of these numbers actually represents
the transmit symbols. The receiver needs to find where these symbols are. This
is the process known as *symbol timing recovery*.

Generally, when the symbol timing recovery is being successful, the result is
that the symbols (dots in the following plot) form a rotating annulus. The
actual receive symbols form "clouds" around their true transmit points, for
example they are concentrated around "-1" and "+1" for BPSK modulation. However,
at this point it is perfectly fine for the constellation to be rotating. What
really matters here is that the points form a rotating ring. Depending on the
SNR level, the "clouds" of points around the true symbols can be visible at this
point, but still rotating.

An example result is provided below. At this SNR level (close 7 dB), the clouds
of points of the BPSK constellation cannot be distinguished, but one can observe
the symbols are rotating and forming a ring.

![Timing Sync Page](img/timing_sync_page_bpsk.gif)

[[Back]](#toc)

## <a name="phase"></a> 5. Phase Synchronization

If you've just read about and observed the results in the "Timing
Synchronization" page, you may be amazed to notice that the "Phase
Synchronization" step has just solved the problem! The rotating constellations
are now "static". In fact, phase synchronization is the process by which a
receiver tracks the phase error (the angle) between the incoming symbols (dots
in the plot) and the expected constellation points (the transmitted
symbols). Every time this error starts building up, the receiver recognises it
by means of estimation and attempts to correct it. When this task is being
successful, you can expect the two plots at the bottom to be showing
approximately static clouds of points around the constellation symbols.

![Phase Sync Page](img/phase_sync_page_bpsk.gif)

[[Back]](#toc)

## <a name="decoding"></a> 6. Decoding

As discussed [earlier](#timing), the transmitter maps a stream of bits into a
stream of symbols. The receiver, correspondingly, recovers a stream of bits back
from a stream of symbols. This is the so-called decoding process, which is done
after the previous phase synchronization step and which can be monitored in the
decoding page of the GUI.

The decoding page shows the input and output of the [Turbo
decoder](https://en.wikipedia.org/wiki/Turbo_code) that is used in the
receiver. The input is a stream of log likelihood ratios (LLRs), which
essentially indicate the likelihood of a given bit being 0 or 1. A high positive
LLR value corresponds to high confidence that the bit is a 0, while a very
negative LLR value indicates the bit is a 1. The decoder takes those LLR values
and goes a step further. It processes long groups of bits called *codewords* and
maps them to shorter groups of bits called *datawords*. In our case, each
codeword has 12300 bits and is mapped to a dataword of 6144 bits. In this
process, the decoder can detect and correct bit errors, so that information can
be recovered more reliably. The result in the output of the decoder is a stream
of bits corresponding to datawords, which are then plotted in the bottom of this
GUI page.

You should expect LLRs and bits to be moving around once your receiver is
properly set-up and receiving data from the Blockstream Satellite network.

![Phase Sync Page](img/decoding_page_bpsk.gif)

[[Back]](#toc)

## <a name="agc"></a> 7. Auto. Gain Control

The last GUI tab allows monitoring of the automatic gain controller. In summary,
the goal of an automatic gain control (AGC) scheme is to scale the input signal
such that it becomes distributed over the maximum range allowed for the number
representation that is adopted for the samples. Also, it ensures that numbers
being processed by the subsequent blocks of the receiver processing chain (after
the AGC) are not overflowing and neither underflowing.

You should expect a visible difference between the input and output spectra of
the AGC. Refer to the following example:

![Auto. Gain Control Page](img/agc_page_bpsk.gif)

[[Back]](#toc)

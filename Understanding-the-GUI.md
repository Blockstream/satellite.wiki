The graphical user interface (GUI) launched by the `rx_gui.py` script is meant
to be used for monitoring and debugging. It has been developed with the goal of
providing comprehensive insights about the performance of your Blockstream
Satellite receiver and to facilitate identification of any eventual problems in
your setup.

The following guide introduces the results that are expected in each of the GUI
pages, as well as an overview of the underlying concepts. The information is
organized in correspondence to the GUI tab labels, as follows:

<a name="toc"></a>
1. [SNR](#snr)
2. [Frame Sync](#frame)
3. [Frequency Synchronization](#freq)
4. [Timing Synchronization](#timing)
5. [Phase Synchronization](#phase)
6. [Demodulation](#demod)
7. [Automatic Gain Control](#agc)

## <a name="snr"></a> 1. SNR

SNR stands for signal-to-noise ratio and, as the name suggests, consists in a
metric used to evaluate the quality of the signal in the presence of noise. The
bigger the value is, the more the signal prevails when compared to the
underlying noise. Hence, during antenna positioning, you should generally
attempt to maximize these measurements.

There are a few mathematical definitions related to SNR and the one specifically
being displayed in this page is more strictly called *Modulation Error Ratio*
(MER). In particular, two MER measurements taken in different positions within
the receiver processing chain are displayed. The first (at the top) corresponds
to the signal in the input to the block that identifies frame boundaries in the
incoming signal (the so-called *frame synchronizer* block). The second (at the
bottom), in turn, is the MER corresponding to the signal in the input to the
decoder.

One important difference between the two MER measurements is that the top MER
plot is always being displayed, while the bottom one is only measured once frame
boundaries are successfully identified in the incoming signal. Hence, if you are
still positioning your antenna, you should not expect to see updates to the
bottom plot until the antenna is picking the signal reasonably well. Another
relevant observation is that you should expect the bottom MER values to be
slightly higher than the measurements in the top-most plot. This is because the
MER computed in the input to the decoder benefits from all baseband processing
blocks in the receiver prior to the information decoder. These blocks, in turn,
work very hard to improve signal quality as much as possible before decoding is
attempted.

The following animated GIF shows one example of operation. You should generally
seek at a minimum an SNR around this level. Nevertheless, note that higher
values are always preferable.

![SNR Page](img/snr_page.gif)

[[Back]](#toc)

## <a name="frame"></a> 2. Frame Synchronization

Frame synchronization consists in the process of finding the boundaries of the
transmitted frames within an incoming signal. The incoming signal arrives as
continuous radio waves, which are then sampled by your receiver and turned into
a sequence of samples (numbers). The receiver software, then, has to interpret
these numbers and be able to identify where in the sequence lies the start of
each frame transmitted by the Blockstream Satellite network.

This GUI page shows three useful plots. First of all, the one labeled as
"Preamble Matched Filter Output" (also known as PMF output) corresponds to a
mathematical operation that ideally results in a prominent peak whenever the
start of a frame is being processed. This operation is carried in the complex
domain, so that the result is composed by real and imaginary parts. You can
expect to see a peak in any of these components, as well as with any sign (a
negative peak is perfectly acceptable). What really matters is that your antenna
is positioned such that the referred peaks ultimately appear. If no peak is
being observed, it means your receiver is not being able to identify any frame
within the incoming signal.

Secondly, the plot labeled "Frame Timing Metric" (top right) is highly related
to the PMF output, but with one subtle difference. The timing metric normalizes
the absolute of the PMF output by the energy of the incoming signal, such that
similar and non-negative peak amplitudes are observed regardless of energy
levels. This metric is what is used by the frame synchronizer module in the
end. Again, you should expect a prominent peak, but this time a necessarily
positive one. Refer to the example that follows.

Lastly, the plot at the bottom part of the window gives a further perspective
related the PMF output. In particular, it plots how the peak of this output
varies over time, spanning a duration corresponding to 8 consecutive frames. You
should expect to see the peak values oscillating around a similar value once
your antenna is well positioned.

![Frame Sync Page](img/frame_sync_page.gif)

[[Back]](#toc)

## <a name="freq"></a> 3. Frequency Synchronization

Frequency synchronization is an essential step for the operation of your
receiver. The essence of the problem is that when two devices attempt to
transmit or receive at a given frequency, each one will do so with a different
error (due to hardware properties). Hence, a receiver needs to estimate its
frequency difference relative to the transmitter and correct this error when
attempting to decode the incoming signal.

In this GUI page, you can see the spectrum of the receive signal before and
after the frequency correction. You should expect the corrected version (in red
below) to be better centralized around the origin (0 Hz). For your reference,
the amount (in Hz) by which the incoming signal is being corrected in frequency
can be seen within the "Coarse Freq. Offset Estimation Plot".

Lastly, the frequency offset estimation can also be debugged. The offset value
originates from a mathematical operation whose result is shown in the bottom
right corner plot (labeled "Freq. Offset Estimation FFT"). In a nutshell, the
resulting estimation corresponds to the index where a peak value can be observed
in this plot. During normal operation, you should expect to see a prominent peak
somewhere, depending on the frequency error presented by your hardware at any
given moment. The following animated GIF presents an example result:

![Freq. Sync Page](img/freq_sync_page.gif)

[[Back]](#toc)

## <a name="timing"></a> 4. Timing Synchronization

When a transmitter attempts to send information through a digital communications
system, at some point it maps a stream of bits into numbers that are widely
known as "symbols", each carrying or more bits. The digital receiver, in turn,
when acquiring the radio waves, first converts the analog signal to digital form
by sampling the incoming signal. The result is a sequence of numbers. However,
among this sequence of numbers, the receiver still needs to find where the
transmitted symbols are (yes, receivers are not that simple).

Generally, when this task is being successful, the result is that the symbols
(dots in the following plot) lie within clear clouds around points known as
"constellation points". In this stage, it is perfectly fine for the
constellation to be rotating. What really matters here is that the points are
distributed within four visible rotating groups. If all you can see is a single
cloud with no clear demarcation, then you can infer a problem.

An example is provided below:

![Timing Sync Page](img/timing_sync_page.gif)

[[Back]](#toc)

## <a name="phase"></a> 5. Phase Synchronization

If you've just read about and observed the results in the "Timing
Synchronization" page, you may be amazed to notice that the "Phase
Synchronization" step has just solved the problem! The rotating constellations
are now static. In fact, phase synchronization is the process by which a
receiver tracks the phase error (the angle) between the incoming symbols (dots
in the plot) and the expected constellation points (the transmitted
symbols). Every time this error starts building up, the receiver recognises it
by means of estimation and attempts to correct it. When this task is being
accomplished successfully, you can expect the two plots at the bottom to be
showing static clouds of points around the constellation symbols.

![Phase Sync Page](img/phase_sync_page.gif)

[[Back]](#toc)

## <a name="demod"></a> 6. Demodulation

The demodulation page plots the information being decoded in the receiver. It
presents plots both for the stream of bits and for the corresponding stream of
bytes. You should expect bits and bytes moving around once your receiver is
properly set-up and receiving data from the Blockstream Satellite network.

![Phase Sync Page](img/demodulation_page.gif)

[[Back]](#toc)

## <a name="age"></a> 7. Auto. Gain Control

The last GUI tab allows monitoring of the automatic gain controller. In summary,
the goal of an automatic gain control (AGC) scheme is to scale the input signal
such that it becomes distributed over the maximum range allowed for the number
representation that is adopted for the samples. Also, it ensures that numbers
being processed by the subsequent blocks of the receiver processing chain (after
the AGC) are not overflowing and neither underflowing.

You should expect a small difference between the input and output spectra of the
AGC. Refer to the following example:

![Auto. Gain Control Page](img/agc_page.gif)

[[Back]](#toc)

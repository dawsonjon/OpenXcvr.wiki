# Hardware Design

## Receiver

### Band-pass filters

![Band-pass Filters](images/band-pass.png)

The Quadrature Sampling Detector (QSD) mixer uses a square wave local oscillator and is therefore sensitive not only to the tuned frequency but also to odd harmonics, the strongest being the third harmonic (3x the tuned frequency). To prevent signals at the harmonic frequencies interfering with the signal of interest, a band-pass filter is placed in front of the receiver.

The entire HF spectrum is broken down into a number of bands each with a separate band-pass filter. To prevent the third (and higher harmonics) from being received, the high cut-off frequency must not be greater than the 3x the lower cut-off frequency. In the real world, filters roll off slowly, so we ideally to allow some extra margin say 2x the lower cut-off frequency.

Using this approach, we can cover the whole HF spectrum from 3MHz to 30MHz with only four filters.

Band | f1 (MHz) |  f2 (MHz)
-|-|-
0 | 16 | 30
1 | 8 | 16
2 | 4 | 8
3 | 2 | 4

This technique is used in both the soft-rock (ensemble) and mcHF designs (among others), using an analogue multiplexer to switch between bands. The QRP-labs design uses much narrower plug-in BPF modules which each pass on of the HF ham bands. The QRP-labs design does a better job of filtering out unwanted signals outside the ham bands, but a filter is needed for each band (which would be a lot of filters). The OpenXcvr design uses a 4 band filter to reduce cost, and allow a general coverage design that could also be used for Short Wave Listening (SWLing). 

In common with the mcHF design, wire-wound surface mount inductors are used. The surface mount inductors reduce cost and board area but still provide a reasonably high Q factor. The 2MHz lower frequency limit of band 3 will probably allow reasonable performance on the 1.8MHz (160m) band, due to the slow roll-off of the filter. To allow maximum flexibility, e.g. for commercial broadcast on LW and MW bands, a bypass option is also included. 

The resistor and inductor values were calculated using an [online calculator](https://rf-tools.com/lc-filter/). The filters are all 3rd order Chebyshev designs, the surface mount inductors are only available in a limited range of values, so the E6 range was chosen. The impedance of both the input and output impedance is 50 ohms.

### Quadrature Sampling Mixer

![Quadrature Sampling Detector](images/RX_mixer.png)

There a few variations on the basic design that have been used in previous projects. The soft-rock receivers use a transformer to create positive and negative versions of the signal, and the analogue switch passes either the positive or negative signal to a single-ended amplifier to achieve a mixing effect. The QRP-kits also uses a transformer to create a positive and negative version of the input signal, but both positive and negative versions of the signal are passed to a differential (instrumentation) amplifier.

In the early prototypes, a differential amplifier was used to eliminate the hand-wound transformer, but this required 3 dual op-amps which increased the cost. I have now switched to a transformer based approach, using a single-ended amplifier, which only requires a single dual op-amp IC. A prototype showed very similar performance between the two designs.

The soft-rock uses an LT6231 op-amp, whereas the QRP-labs design uses an LM4562 op-amp. The LT6236 has better noise performance than the LM4562 but is more expensive. The prototype receiver used a QRP-labs receiver and this gave very good results. For this reason, the less expensive LM4562 was chosen, but using an 8-pin SOIC package rather than a DIP package. The 2 devices are footprint compatible so it should be possible to substitute either device (although I haven't tried this).

### I/Q ADC

![Audio ADC](images/ADC.png)

The MAX 10 device has an in-built 12-bit ADC, I did some experiments using the inbuilt ADC, but I didn't get very good results. I think that the 12-bit ADC just doesn't have sufficient dynamic range for this application. I considered using a programmable gain amplifier to drive the ADC but rejected this idea because it would be more expensive than using a dedicated audio ADC and would not have performed as well. A number of modules using a 24-bit stereo [PCM1802 ADC](http://www.ti.com/lit/ds/symlink/pcm1802.pdf) are available cheaply on eBay, one of these modules was selected for the prototype and it worked well. These ADCs are inexpensive and provide more than adequate dynamic range. They also allow a decent sample rate of 96kS/s providing more than enough bandwidth for the modes used on HF ham bands. 

### 1-bit sigma-delta Audio DAC

The FPGA processes the I/Q signals provided by the PCM1802 ADC, producing a mono audio signal. This signal needs to be converted into an analogue signal to drive the headphone/speakers. This DAC doesn't need to be Hi-Fi grade, the audio output of the radio only has a limited dynamic range and bandwidth (3KHz is enough to reproduce intelligible speech). A sigma-delta modulator allows a DAC to be constructed using a single FPGA GPIO pin, followed by a simple RC filter with a cut-off frequency of ~3KHz. The sigma-delta DAC works on the principle that bandwidth can be traded for an improved signal to noise ratio (SNR). In this case, the GPIO pin is toggled at a rate of 150MHz while the highest frequency of interest is only 3KHz, this gives an oversampling ratio of 25000. Ordinarily, an extra bits-worth of SNR is gained each time the sample rate is multiplied by 4, in this case giving about 7 bits. A sigma-delta modulator provides noise shaping, this moves the majority of the quantisation noise out of the band of interest, where it is removed by the filter. For a first-order sigma-delta modulator, we get approximately twice as many bits for the same oversampling ratio. This is equivalent to ~14 bits, which is plenty.

### Audio amplifier

![Audio Power Amplifier](images/audio_pa.png)

The sigma-delta ADC provides enough dynamic range to allow a digital volume control to be implemented in the FPGA, reducing the parts count and cost. The prototype audio amplifier uses an LM386, with the minimum gain of 20x. Since the gain was more than necessary, a trim pot was used to set the maximum attenuation. In order to reduce the cost, a more modern and very inexpensive TPA711D replaced it. The TPA711D is configured to have a fixed gain of x10, also removing the cost of the trim-pot. A low-pass RC filter removes the switching noise introduced by the sigma-delta DAC.

### Microphone pre-amplifier

![Microphone pre-amplifier](images/microphone_preamp.png)

The first prototype design used a max9814 based module with an electret condenser microphone. The max9814 gave enough gain to drive the 0-3v input of the FPGAs built-in ADC, and the inbuilt AGC also worked well. The AGC also has the effect of amplifying background noise, which isn't really desirable for a communications transmitter. For this reason, it was decided to use a simple operation amplifier with a fixed gain of 60dB. The FPGA has sufficient capacity to provide any gain control/compression that might be needed. The amplifier uses a very cheap MCP6002 dual op-amp. The other half of the amplifier is used to generate a 2.5v split supply rail to bias signals in the FST3253 bus switches.

## Transmitter

### RF PA

![RF Power Amplifier](images/RF_pa.png)

The OpenXCVR is designed to have a low-cost yet efficient QRP-level power amplifier. A simple and efficient design reduces the cost, and allows for portable battery powered operation.

The RF power amplifier draws upon a number of CW transmitters that use the BS170 n-channel MOSFET in a switching configuration to achieve a very high efficiency. [These](https://www.qrpkits.com/mbdc.html) [designs](https://www.qrpkits.com/survivor.html) [by](https://www.qrpkits.com/tribander.html) [KD1JV](https://www.qrpkits.com/pfr3.html), the [norcal 2030](http://www.norcalqrp.org/nc2030.htm), this [design by kk9jef](https://kk9jef.wordpress.com/2016/05/27/an-si5351-driven-qrp-amplifier/) and the [QCX+](https://www.qrp-labs.com/qcxp.html) all use similar designs to give 5W(ish) with a 12v supply.

Some background info on these types of design can be found in [these](http://www.norcalqrp.org/files/Class_E_Amplifiers.pdf) [articles](https://web.archive.org/web/20041119005230/http://www.aoc.nrao.edu/~pharden/hobby/_ClassDEF1.pdf) give some background on switched-mode RF amplifiers. The main drawback from this kind of amplifier is that the output is non-linear, in an ideal amplifier the transistors would always be fully-on or fully-off. This is fine for modes with a constant envelope such as CW or FM, but it won't work for AM or SSB.

[These lecture notes](http://rfic.eecs.berkeley.edu/ee242/pdf/Module_6_2_PA_Classes.pdf) describe how the power supply can be varied to control the amplitude of the RF amplifier. [An innovative modification to the QCX](https://github.com/threeme3/QCX-SSB) puts this technique into practice. This type of amplifier turns out to be a very good fit for this project, and actually results in quite a few simplifications to the firmware and hardware. In this scheme the RF amplifier *is* the transmit mixer. 

The baseband signal is present in the transmitter in a rectangular (I and Q) form. This can be converted into polar (phase and magnitude) form using the CORDIC algorithm. (This is a component that already exist in the receiver firmware). The phase amplitude is simply added to the accumulator in the NCO, modulating the phase of the local oscillator. The local oscillator becomes the RF signal that is amplified by the switching RF amplifier. The magnitude component controls the supply voltage to the RF amplifier. This is achieved using an audio amplifier. Since the RF Amplifier is so efficient, it would be a shame to waste power in the audio amplifier. An efficient amplifier capable of supplying more than 5W of audio power is required.

The OpenXcvr uses a [class-D amplifier](https://en.wikipedia.org/wiki/Class-D_amplifier#:~:text=A%20class%2DD%20amplifier%20or,devices%20as%20in%20other%20amplifiers.). The PWM amplitude signal from the FPGA switches a single p-channel MOSFET. A Schottky diode allows current to flow through the output filter inductors while the FET is switched off. The circuit is actually identical to a [buck converter](https://en.wikipedia.org/wiki/Buck_converter), but it is more useful to think of the circuit as an amplifier because the voltage level is changing while the load remains constant. A 5 pole LC filter removes the amplifiers switching noise.

The BS170 transistors forming the RF power amplifier are driven by 74AC series logic that has a 25mA drive strength. To allow maximum drive to each transistor, each transistor is driven by it's own gate. The fourth gate conveniently switches off the amplifier when in recieve. To help ensure that the transistors get switched completely on, a trimpot provides a variable "bias". Note that the transistors should be off when the drivers are inactive, so the bias voltage is adjusted just below the threshold voltage say 3v. The MOSFET gates can then swing from about around 3-8v. Many similar designs are class-E designs (or "resonate out" the drain-source capacitance) to achieve greater efficiency. This approach limits the bandwidth of the amplifier. Since I want to operate across a range of HF bands, I have decided not to adopt this approach. In practice, the source-drain capacitance of the BS170 is actually relatively low, so the power loss due to this specific capacitance is actually quite low compared to the other losses.

![Output Power Plots](images/output_powers.png)

The flexibility of the FPGA actually allows some other properties of the switching amplifier to be exploited. It is fairly easy to increase the duty cycle of the local oscillator, which in-turn increases the voltage swing of the RF output. Some experiments have shown that higher duty cycles increase the power output. These changes in duty cycle have a similar effect to increasing the turns ratio of an output transformer, giving an improved match between the amplifier and the load. Control of the duty cycle allows the firmware to have some control over the amplifiers output impedance, without any additional expense.

### Low Pass Filter

![Low Pass Filters](images/low-pass.png)

Due to the dithering employed, the TX output should be relatively free from harmonics. The power in the harmonics is effectively converted into wideband noise. Most of this noise lies outside the HF band and is filtered away. However, the Power Amplifier may add additional harmonics and good practice dictates that a low pass filter should be employed after the Power Amplifier to prevent unwanted spurious emissions.

The low pass filter must handle 5 (ish) watts of RF power, so the inductors used in the low pass filter are hand-wound toroidal inductors. OpenXCVR uses a relay switched design similar in principle to [mcHF](http://www.m0nka.co.uk/) and [ubitx](https://ubitx.net/). This [article](https://web.archive.org/web/20121023003631/http://www.gqrp.com/technical2.htm) provides the basic filter designs.

AXICOM d2n relays have been selected because they have been used successfully in other HF applications for example in [ubitx](http://ubitx.net/spectral-purity/) and [easy tr switch](https://www.qrpkits.com/ezseries.html#eztrsw).

### Transmit Receive Switching

The transmit-receive switch simply uses an AXICOM d2n relay to switch the antenna connector between the RF input to the receiver and the RF output from the Power amplifier. A BS170 MOSFET provides the active-low transmit enable signal used by the QRP-labs power amplifier to switch off the bias voltage when receiving.

### Power Meter and SWR meter

![SWR Bridge](images/SWR_bridge.png)

[This article](https://sites.google.com/view/kn9b/digital-swr-meter) describes the design of a QRP SWR meter using an Arduino and a Stockton Bridge. OpenXCVR uses the same basic design but uses spare FPGA analogue inputs to measure the forward and reverse power.

## Transmitter

### Modulator

The modulator converts a signal from the microphone and converts it into a baseband signal feeding the RF section. The RF section of the firmware requires a signal in polar (magnitude and phase) rather than rectangular (I and Q) format. 

AM and FM modulation are reasonably simple. In AM modulation, the microphone signal drives the magnitude amplifier directly, while the phase is held at zero. FM modulation is only slightly more complicated. In this mode, the phase difference between samples (AKA frequency) is taken from the microphone. In other words, the microphone signal is integrated by adding each microphone to an accumulator. The accumulator is the phase output. In FM mode, the amplitude is held at the maximum value.

While AM and FM modulation only effect either the phase or magnitude of the signal, an SSB requires both the phase and frequency components to be modulated. The SSB signal is first generated in rectangular representation and then converted to phase and magnitude representation using a CORDIC component. The microphone input consists only of real samples. The I component is taken directly from the microphone input while the Q component is set to zero. Since the imaginary part of the signal is zero, it follows that the frequency spectrum is symmetrical and includes both positive and negative frequency components.

![DSB Spectrum](images/DSB_Spectrum.svg)

The positive frequency component is the upper sideband, and the negative frequency component is the lower sideband. One method of achieving this is to use a Hilbert transform, and ideal Hilbert transform is a filter that passes all positive frequency components, but removes all negative ones.

![Hilbert Filter](images/Hilbert_Filter.svg)

A reasonable approximation of a hilbert transform can be made using an FIR filter. This approach was used in earlier versions of this project. The main downside of this approach is that the filter has a asymmetrical frequency response. This means that the filter kernel has real and imaginary components. The filter must therefore be constructed from complex multipliers and adders. This requires twice as many multiplications and additions as a filter with a symmetrical response.

![SSB Modulator](images/SSB_Modulator.svg)

## Receiver



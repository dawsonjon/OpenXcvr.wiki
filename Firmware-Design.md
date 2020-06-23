## Transmitter

### Modulator

The modulator converts a signal from the microphone and converts it into a baseband signal feeding the RF section. The RF section of the firmware requires a signal in polar (magnitude and phase) rather than rectangular (I and Q) format. 

AM and FM modulation are reasonably simple. In AM modulation, the microphone signal drives the magnitude amplifier directly, while the phase is held at zero. FM modulation is only slightly more complicated. In this mode, the phase difference between samples (AKA frequency) is taken from the microphone. In other words, the microphone signal is integrated by adding each microphone to an accumulator. The accumulator is the phase output. In FM mode, the amplitude is held at the maximum value.

While AM and FM modulation only effect either the phase or magnitude of the signal, an SSB requires both the phase and frequency components to be modulated. The SSB signal is first generated in rectangular representation and then converted to phase and magnitude representation using a CORDIC component. The microphone input consists only of real samples. The I component is taken directly from the microphone input while the Q component is set to zero. Since the imaginary part of the signal is zero, it follows that the frequency spectrum is symmetric and includes both positive and negative frequency components.

![DSB Spectrum](images/DSB_Spectrum.svg)


## Receiver



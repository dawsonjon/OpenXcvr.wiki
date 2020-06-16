# Open XCVR

A cheap open-source radio transceiver based on the [MAX1000 FPGA module](https://shop.trenz-electronic.de/en/Products/Trenz-Electronic/MAX1000-Intel-MAX10/).

![TX PCB](images/tx_3d_front.png)

# Introduction

There are many HF radio receivers based on a Quadrature Sampling Detector (QSD) mixer, this type of mixer can be made using a cheap analogue switch such as an [FST3253](https://www.onsemi.com/products/interfaces/analog-switches/fst3253). When combined with a Hi-Fidelity Audio ADC, it is possible to realise a sensitive receiver with a high dynamic range.

The [soft-rock](http://www.wb5rvz.org/) and [QRP-labs](https://www.qrp-labs.com/receiver.html) receivers require a PC with a sound card to demodulate the I and Q outputs. [mcHF](http://www.m0nka.co.uk/) and the [Elekraft kx-3](https://elecraft.com/products/kx3-all-mode-160-6-m-transceiver) receivers have built-in Audio ADC and CPU, to replace the PC providing a stand-alone radio.

Projects such as [rpitx](https://github.com/F5OEO/rpitx) and [FPGA-TX](https://github.com/dawsonjon/FPGA-TX) also show that it is possible to build a flexible radio transmitter using a high-speed digital IO pin. I have experimented with building receivers using [similar techniques](https://github.com/dawsonjon/FPGA-radio), and while I have been successful in receiving some signals, I have not been able to achieve sufficient dynamic range to build a useful receiver.

The MAX1000 is one of the cheapest FPGA development cards available, it has sufficient capacity to implement:
- the DSP algorithms needed to demodulate I and Q outputs from a Tayloe mixer
- a stripped-down version (providing an HF capability) of the FPGA-TX project
- a small CPU sufficient to implement a user interface with LCD display and rotary encoder
- a Numerically Controlled Oscillator (NCO) with a 0-150MHz frequency range
- a 1-bit DAC to drive speaker or headphones
- the built-in ADC can be used to digitize the microphone input

As a proof of concept, a prototype design has been built using a combination of kits and modules.
![Prototype](images/proof_of_concept.jpg)

This project is in development, to turn this prototype design into a fully-featured, cheap, HF transceiver. This repository contains the FPGA firmware and PCB designs.

The main aims for this phase of the project are to:
- create a simple design that can be built by a hobbyist without any special equipment
- reduce the cost
- achieve performance similar to or better than existing designs

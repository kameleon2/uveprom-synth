# uveprom-synth
ATmega32A 27c512 R2R DAC X4 Wavetable synth projekt

UVEPROM-SYNTH is an experimental open hardware / software project focused on building a digital synthesizer and sound generator based on classic UV-erasable EPROMs (e.g. 27C256, 27C512) and AVR microcontrollers (ATmega32A / ATmega64).

The goal of the project is to create a simple, transparent, and study-friendly digital audio architecture, inspired by classic 8-bit systems of the 1980s–1990s, while remaining reproducible with modern development tools.

Core concepts

Audio data stored in UVEPROM (wavetable / samples)

AVR-based DDS / wavetable playback

8-bit parallel R-2R DAC

Minimal analog output stage (op-amp / LM386)

Deterministic, interrupt-driven audio timing

Educational and experimental focus

Intended use

Learning digital audio synthesis fundamentals

Experimenting with EPROM-based audio architectures

Recreating classic microcontroller audio techniques

Building hands-on hardware using DIP / THT components

Non-goals

Not a high-fidelity audio system

Not a real-time DSP platform

Not a commercial synthesizer

Not a modern software-plugin-grade instrument

Design philosophy

Simplicity over complexity

Fully transparent signal path (EPROM → DAC → amplifier)

Hardware-centric solutions

Minimal abstraction, maximum inspectability

Typical hardware configuration

ATmega32A / ATmega64 @ 16 MHz

27C256 / 27C512 UVEPROM

8-bit R-2R resistor ladder DAC

Output op-amp or LM386

External crystal oscillator

Project status

Architecture: stable

Core firmware: functional

Audio quality: optimized within 8-bit limits

Documentation: expanding

License

Software / firmware: GPLv3 licenc

Hardware designs: open hardware license (CERN-OHL recommended)

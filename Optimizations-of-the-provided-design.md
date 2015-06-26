I will document a few comments I receive(d) on other forums and per eMail in this Wiki. You are kindly invited to add stuff, too.

Optimizing the design:
Constantin in [PJRCs official forum](https://forum.pjrc.com/threads/27703-Custom-build-Teensy-3-1-PCB-not-responding?p=76559#post76559)stated the following improvements:
[...] _and my only comment is that the two lines going from the bootloader to the I2C headers on the MK20 are not needed. Simplifies things somewhat and takes 3 seconds to do. The 5x5mm QFN bootloader chip also needs fewer capacitors, is smaller, and requires no via transitions to be implemented. Helps on a more common 2-layer board!_ [...]

As Paul also stated in the forum that the I2C connection is not necessary I have removed it from the "reference" board, too.
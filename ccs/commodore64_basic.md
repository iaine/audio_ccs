###  Commodore 64 (1983)


## Author

## Language

BASIC 

## Source

Commodore 64 Programmer's Reference Guide, Commodore Business Machines, Inc.

User's Reference Manual. Commodore BASIC Version 4.0. 1980.

## Software / Hardware

Commodire PET. No sound chip. Wire up a speaker. 


Commodore C64 (6581 Sound Chip)

## Context

Sound synthesizer had 3 voices, addressable, ADSR envelope, filtering, modulation, and "white noise". All contained in 6581 "SID" chip. 

## Code

POKE mem num - mem is a memory location started at 54272 to 54296 for sound or 54272 + (0 - 24) . num is an integer between 0 and 255. 

PEEK mem - peek at the value in the defined mem register. 

POKE stores a value in the chip htat needs to be cleared. 

DATA command used to set the waveform. 

Register 24 on 6581 is volume. 

To create a note, you need to find the note frequency (F <sub>n</sub> = F<sub>out</sub> / 0.06097). Then you need the high frequency ( F<sub>hi</sub> = INT(F<sub>n</sub> / 256) ) and the low is F<sub>low</sub> = F<sub>n</sub>-(256* F<sub>hi</sub>)

ADSR is set by POKEing the next register. 

Duration = 1/16 second
Octave = 0 - 7
Note - 0 - 11

Duration in chip is set at 1/16 second (p. 190) or ((((Duration *8) + Octave ) * 16) + Note)

Waveforms changed in a function:

PW<sub>n</sub> = H<sub>pw</sub> * 256 + L<sub>pw</sub>

PW<sub>out</sub> = (PW<sub>n</sub> / 40.95) %

Contains 3 filters. High filter, low, and bandpass each activate by a different register in the SID. 

Modulation achieved through for loops. 

## Provocations

There is no SOUND command in Commodore BASIC (basic 4.0 guide) only POKE. 

Why is sound ignored by designers? (http://blog.tynemouthsoftware.co.uk/2022/05/pet-sounds.html)

The above post has a solution that alternates a piezo buzzer, sort  of confirmed by the post in https://www.vintage-radio.net/forum/showthread.php?t=191950

## Source Code



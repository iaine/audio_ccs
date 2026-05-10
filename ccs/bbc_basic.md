###  BBC Basic (1992)

## Version 

Basic VI


## Author

Acorn Computers

## Language

BASIC

## Source

BBC Basic Reference Manual

## Software / Hardware

Designed for BBC and Acorn machines. This dialect was created for the BBC's programme to educate the population about computers and programming rather than relying on magazines. 

Machine uses RISC OS 2/3?

ARM assembler.

Controlled the sound synthesizer that enabled emulation of up to 8 instruments. 

## Context

Sixth version of the BBC dialect of BASIC for the BBC and Acorn machines.

## Code

SOUND ON / OFF  - turn ssound on and off. 

VOICE n - enabled different numbers of voices. n defaults to 1 but can go up to 8. 

Calling VOICE NAME presents a list of the in-build instruments from the synthesizer. 

CHANNELVOICE channel  voicename - enables the allocation of waveform to each voice. (Note that RISC OS names _channel_ a for BBC's _voice_ and calls BBC's _wave-form_ a _voice_).  

STEREO channel position - enables positioning of sound per channel. -127 is fully to left to 127 to full right. There are only 7 actual positions, based on a range of values. 

SOUND channel amplitude pitch duration (after) - create a note. 

* channel - as earlier. 

* amplitude - from 0 to -15 where -15 is loudest. (Echoes f decibel scale?). Alternatively use logarithmic value between 256 and 383. Chage of 16 is doubling or halving of volume 

* pitch - from 0 (A#1) to 253 (D6). Moves in steps of 4 for a quarter of a semi-tone. Finer control gained by defining 15 bit number inbetween 256 and 32767. Can also represented in hexadecimal from C#1 to B9. 

* duration - determines duration from 0 to 254 using 20ths of a second - 20 == 1 second. 255 is continuous until escape hit. 256 - 32767 is also durations of 20th of a second. 

* after - sounds where a bar is for music or control. If after is -1, the sound being palyed will synchronise to the last sound time:
SOUND 1, -10, 200, 20, 100
SOUND 2, -10, 232, 20, -1
means two sounds are synchronized and an octave apart. Needs to be restored after use. 

BEATS n - synchronizes channels sing a beat. Set to 1 and counter of 0 to n-1 starts. 

TEMPO n - determines rate of BEAT counter. Hexadecimal fraction where last 3 numbers are the fraction. 

Suppose we wanted a 4/4 time with 8 computer beats to musical beat (32 computer beats to bar). Assume musical tempo of 125. Means 125 * 8/60 computer beats per second or 125 * 8/60/100 for a centi-second. Multiply the centi-second by 4096 to get the TEMPO value of 683 .

TEMPO 683
BEATS 32

Increasing tempo slows duration between two notes. 

## Provocations

Sound has its own section in this manual after the visual display. 

Abstraction away from the OS terms. 

## Source Code



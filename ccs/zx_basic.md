###  ZX Spectrum (1982)


## Author

Stephen Vickers

Robin Bradbeer (ed.)
## Language

BASIC

## Source

Stephen Vickers. Robin Bradbeer (ed). 1983. ZX Spectrum BASIC programming 2ed. Sinclair Research. 

## Software / Hardware

ZX Spectrum had an internal speaker. Also had an earphone and microphone. Both could be used to attach speakers to listen in different ways. 

## Context

## Code

BEEP duration pitch - duration is given in seconds. pitch is number of semitones above and below middle C (negative numbers to descend). Each increase is by 1 with 12 to change octave. 

duration can be altered for different musical traditions. Quarter tones in duration?
## Provocations

Spectrum manual notes that Indian music uses different times from Western. Are sound programming languages focussed on the West? 

## Source Code

Suggestion of setting a variable ```key``` and usign that to set a key (like C minor) and calculating off that key. 

A variable like ```crotchet``` to control time. 

```
29 BEEP .5,#: BEEP .5,2.939: BEEP .5,3.99: BEEP .5,4.99:
BEEP .5,7.92: BEEP .5,9.94: BEEP .5,10.99: BEEP .5,12: STOP
```
ZX Spectrum programming (p. 137)

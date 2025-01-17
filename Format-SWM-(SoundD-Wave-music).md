This is a description of the **SWM** format used to store wave-based song collections managed by the SymbOS Sound Daemon.

SWM is a kind of optimized, RLE-packed and ZX0-compressed Amiga MOD format and can store multiple songs in one file, using the same channels and samples if possible.

### Header
```
0000      2B    "WM"
0002      1W    bit 0-14 -> total uncompressed length of the following data without sample PCM data
                bit 15   -> data is ZX0 compressed
```
When compression is used, the following parts "Song information", "Sample information", "Pattern information", "Channel data" are compressed as one package in [SymbOS ZX0 compression format](SymbOS-ZX0-compression-format).


### Song information
```
0000      1B    number of samples (1-63)
0001      1B    number of pattern (1-255)
0002      1B    number of channels per pattern (currently only 4)
0003     13B    *res*
0016     32B    subsong lengthes in global playlist
0048    ???B    global playlist (sum[subsong lengthes])
                    1B   pattern id (0-255)
```
### Sample information
```
????    ???B    sample data (number of samples*8)
                    2B   0
                    2B   length
                    2B   repeat offset
                    1B   volume (0-64)
                    1B   finetune (-8 - 7)
```
### Pattern information
```
????    ???B    pattern information (number of pattern*number of channels*2)
                    1W   channel 1 offset (starting from "Song information" byte 0000)
                    1W   channel 2 offset
                    1W   channel 3 offset
                    1W   channel 4 offset
```
### Channel data
```
????    ???B    packed channel data (see below for description)
```
### Sample PCM data
```
????      ?B    sample data (8bit signed)
```


## Details

### Note data
Each channel contains 64 note positions, each consists of 4 bytes:
```
byte 0    byte 1    byte 2    byte 3
00iiiiii  00nnnnnn  eeee0000  dddddddd

  iiiiii    instrument (1-63, 0=empty/last one)
  nnnnnn    note ID (1-36, 0=empty)
    eeee    effect (#0-#F)
dddddddd    effect data (#00-#FF)
```
### Periods
Note IDs will be converted into the following Amiga-like periods:
```
01-12 -> 856,808,762,720,678,640,604,570,538,508,480,453
13-24 -> 428,404,381,360,339,320,302,285,269,254,240,226
25-36 -> 214,202,190,180,170,160,151,143,135,127,120,113
```
### Packed channel data
Channel data is packed using an RLE-style methode. The upper two bits of the next byte describe what should be done.
```
00iiiiii                     -> full 4 byte of note data
  00nnnnnn eeee0000 dddddddd    (instument, note, effect, effect data)
01xxxxxx                     -> use again note data from position actual-(64-x)
10xxxxxx                     -> x+1 empty notes (0,0,0,0)
11xxxxxx                     -> repeat last note x+1 times
```

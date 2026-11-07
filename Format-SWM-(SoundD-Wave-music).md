This is a description of the **SWM** format used to store wave-based song collections managed by the SymbOS Sound Daemon.

SWM is a kind of optimized, RLE-packed and ZX0-compressed Amiga MOD format and can store multiple songs in one file, using the same channels and samples if possible. Since 11/2026 it also carries what ScreamTracker 3 (S3M) modules need: 8 channels, a volume field per note, 8 octaves, a sample offset effect.

### Header
```
0000      2B    "WM"
0002      1W    bit 0-14 -> total uncompressed length of the following data without sample PCM data
                bit 15   -> data is ZX0 compressed
```
When compression is used, the following parts "Song information", "Sample information", "Sample offset table", "Pattern information", "Channel data" are compressed as one package in [SymbOS ZX0 compression format](SymbOS-ZX0-compression).


### Song information
```
0000      1B    number of samples (1-63)
0001      1B    number of pattern (1-255)
0002      1B    number of channels per pattern (4 or 8)
0003      8B    panning per channel (0 = default [L R R L L R R L], else OPL4 panpot + 1)
0011      1B    flags
                    +1  volume slides (Axy, 5xy, 6xy) also run on the first tick of a row (ST 3.00 files)
                    +2  extended notes: note 1 = period 3424, 8 octaves (see "Periods");
                        without this flag the notes are 1-36 = period 856-113 (files before 11/2026)
                    +4  a sample offset table follows the sample information
0012      4B    *res*
0016     32B    subsong lengthes in global playlist
0048    ???B    global playlist (sum[subsong lengthes])
                    1B   pattern id (0-255)
```
### Sample information
```
????    ???B    sample data (number of samples*8)
                    2B   0
                    2B   length
                    2B   repeat offset (#FFFF = no loop)
                    1B   volume (0-64)
                    1B   finetune (0-15 like MOD: 1-7 = +1/8..+7/8, 8-15 = -8/8..-1/8 halftone)
```
### Sample offset table
Only present with flag +4. One entry for every pair (sample, offset) the effect 9xx uses; the Sound Daemon creates a wave header per entry when the music is loaded (the header points into the sample data from the offset on, so no sample data is copied) and takes the wave IDs out of the effect range 64-127.
```
????      1B    number of entries (1-64)
????    ???B    entries (number of entries*3)
                    1B   sample (1-63)
                    1B   offset (/256, the xx of 9xx)
                    1B   0 (the Sound Daemon stores the wave ID here at load time)
```
### Pattern information
```
????    ???B    pattern information (number of pattern*number of channels*2)
                    1W   channel 1 offset (starting from "Song information" byte 0000)
                    1W   channel 2 offset
                    ...  one word per channel (4 or 8)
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
00iiiiii  vnnnnnnn  eeeevvvv  dddddddd

  iiiiii    instrument (1-63, 0=empty/last one)
 nnnnnnn    note ID (1-96 with flag +2, 1-36 without; 0=empty)
   vvvvv    volume field (bit 4 in byte 1, bits 0-3 in byte 2): 0 = keep the volume,
            1-31 = set the volume from silent (1) to full (31); applied before the effect
            of the row, so Cxx still wins and a volume slide starts from it
    eeee    effect (#0-#F)
dddddddd    effect data (#00-#FF)
```
### Effects
The MOD effects 0-F (E0-EF) as in ProTracker, plus
```
9xx    sample offset: the sample starts at byte xx*256 (needs an entry (sample, xx) in the
       sample offset table). The loop stays where it is; when the offset lies behind the loop
       start, the loop starts at the offset. An offset beyond the sample end plays the loop of
       a looped sample and nothing of a sample without loop.
```
The effects 8 and D are unused (D = pattern break is converted to BFF).

### Periods
Note IDs are converted into Amiga-like periods. Without flag +2 (files before 11/2026):
```
01-12 -> 856,808,762,720,678,640,604,570,538,508,480,453
13-24 -> 428,404,381,360,339,320,302,285,269,254,240,226
25-36 -> 214,202,190,180,170,160,151,143,135,127,120,113
```
With flag +2 (8 octaves, the notes 25-60 are the old notes 1-36):
```
01-12 -> 3424,3232,3048,2880,2712,2560,2416,2280,2152,2032,1920,1812
13-24 -> 1712,1616,1524,1440,1356,1280,1208,1140,1076,1016,960,906
25-36 -> 856,808,762,720,678,640,604,570,538,508,480,453
37-48 -> 428,404,381,360,339,320,302,285,269,254,240,226
49-60 -> 214,202,190,180,170,160,151,143,135,127,120,113
61-72 -> 107,101,95,90,85,80,76,72,68,64,60,57
73-84 -> 54,51,48,45,43,40,38,36,34,32,30,28
85-96 -> 27,25,24,23,21,20,19,18,17,16,15,14
```
Slides stop at the periods 14 and 3424.

### Packed channel data
Channel data is packed using an RLE-style methode. The upper two bits of the next byte describe what should be done.
```
00iiiiii                     -> full 4 byte of note data
  vnnnnnnn eeeevvvv dddddddd    (instument, note, effect, effect data; see "Note data")
01xxxxxx                     -> use again note data from position actual-(64-x)
10xxxxxx                     -> x+1 empty notes (0,0,0,0)
11xxxxxx                     -> repeat last note x+1 times
```

### Limits of the Sound Daemon
- The uncompressed data without the sample PCM data (everything inside the ZX0 package) must fit into 26.5K; MUSLOD returns "cpu memory full" otherwise.
- The OPL4 has 128 wave headers in RAM (waves 384-511): 63 for the music samples, the rest (IDs 64-127) for the sample offset variants of the loaded music and for the effects (SWX). A collection which does not fit gives "OPL4 memory full".
- The player runs at 50 ticks per second (MOD tempo 125).

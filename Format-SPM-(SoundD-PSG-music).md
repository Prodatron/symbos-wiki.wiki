This is a description of the **SPM** format used to store PSG-based song collections managed by the SymbOS Sound Daemon.

SPM is not much more than an Arkos Tracker AKG file (compiled song for generic player) with a packed relocator table attached. All data behind the header can optionally be in compressed form.

### Header
```
0000      2B    "PM"
0002      1W    bit 0-14 -> total uncompressed length of the following data
                bit 15   -> data is ZX0 compressed
```
When compression is used, the following parts "AKG data" and "Relocator table" are compressed as one package in [SymbOS ZX0 compression format](SymbOS-ZX0-compression-format).

### AKG data

```
0000      1W    length of the AKG data
0002      1W    length of the relocator table
0004   ????W    AKG data (compiled to address #0004)
```

### Relocator table

The data stream of the packed relocator table describes which words in the AKG/AKX data must be modified for the new location in memory.
```
1xxxxxxx            -> skip X bytes and relocate one 1 word
0xxxxxxx yyyyyyyy   -> skip X bytes and relocate Y words (Y can be 0 as well)
00000000 00000000   -> EOF
```

This is a description of the **SPX** format used to store PSG-based effect collections managed by the SymbOS Sound Daemon.

SPX is not much more than an Arkos Tracker AKX file (compiled effects for effect player) with a packed relocator table attached. All data behind the header can optionally be in compressed form.

### Header
```
0000      2B    "PX"
0002      1W    bit 0-14 -> total uncompressed length of the following data
                bit 15   -> data is ZX0 compressed
```
When compression is used, the following parts "AKX data" and "Relocator table" are compressed as one package in [SymbOS ZX0 compression format](SymbOS-ZX0-compression-format).

### AKG data
```
0000      1W    length of the AKG data
0002      1W    length of the relocator table
0004   ????W    AKG data (compiled to address #0004)
```

### Relocator table

[See here](Format-SPM-(SoundD-PSG-music)#relocator-table).
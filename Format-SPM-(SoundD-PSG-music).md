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
```

### Relocator table

```
```

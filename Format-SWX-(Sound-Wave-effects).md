This is a description of the '''SWX format''' used for storing wave-based sound effect collections, which are handled by the SymbOS Sound Daemon.

### Header
```
0000      2B    "WX"
0002      1W    total data length of the following sample definitions (=1+8*number of samples)
```

### Sample definitions
```
0000      1B    number of samples (1-192)
0001    ???B    sample definitions (number of samples*8)
                    2B   0
                    2B   length
                    2B   repeat offset
                    1B   0
                    1B   *res*
```

### Sample PCM data
```
????      ?B    sample data (8bit signed)
```

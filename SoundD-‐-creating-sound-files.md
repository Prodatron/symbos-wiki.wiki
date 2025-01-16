The Symbol Sound Daemon offers the possibility to play music and effects platform independent in your own applications, without having to worry about the existing sound hardware and its control. A music file can contain several pieces of music, also called songs, and an effect file can contain a collection of effects. Two different types of sound hardware are supported, PSG-based ("chip music") and wavetable-based (modern PCM technology). PSG sound can be played directly by almost all supported SymbOS platforms using the internal AY chip or similar hardware; wavetable music requires an OPL4 sound card.

### Sound file types

There are therefore four different types of sound files:

* Music collections for PSG devices ([SPM](Format-SPM-(SoundD-PSG-music)))
* Effect collections for PSG devices ([SPX](Format-SPX-(SoundD-PSG-effects)))
* Music collections for wavetable devices ([SWM](Format-SWM-(SoundD-Wave-music)))
* Effect collections for wavetable devices ([SWX](Format-SWX-(SoundD-Wave-effects)))

The handling of PSG effects and PSG music pieces is based on the Arkos Tracker 2 and its player, which is why they have to be created from Arkos Tracker files.

Wavetable-based effects are generated from WAV files, music pieces from MOD files known from the Amiga. The latter are converted into a proprietary optimized and compressed format.

## Conversion

The following describes how to create sound daemon files from the respective sources, which can then be used for your own applications.
Please download the Sound Daemon conversion package here.
These scripts must be placed in the same directory as the music files you want to convert.

### Creating PSG music collections

* create a song project with Arkos Tracker 2 (AT); create all the required songs in the same project by using the subsong function
* if you have the music pieces in different AT files, you can use the "AKS_Merger" script to merge them into a single file (see below)
* export the song project in AT as an "AKG" file: "File" -> "Export" -> "Export as Generic (AKG)"
* convert the AKG file to an SPM file using the PSG_CONVERT.PY script:

```
python3 psg_convert.py [filemask].akg M
```
The command line tool "SongToAkg.exe" must be placed in the same directory. You can convert a single file or, by using a file mask, multiple files in batch mode.

The created SKM files can then be tested with the "soundt.exe" tool under SymbOS.

### Creating PSG effect collections

* create a song with Arkos Tracker 2 (AT) and add all the instruments you want to use as effects
* the order of the instruments is the same as the order of the effects in the SPX file, with the first one starting with ID 0
* save the song as an "AKS" file: "File" -> "Save song"/"Save song as..."
* convert the AKS file into an SPX file using the PSG_CONVERT.PY script
```
python3 psg_convert.py [filemask].aks X
```
The command line tool "SongToSoundEffects.exe" must be placed in the same directory. You can convert a single file or, by using a file mask, multiple files in batch mode.

The created SPX files can then be tested with the "soundt.exe" tool under SymbOS.

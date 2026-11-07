## Overview

The SymbOS Sound Daemon offers the possibility to play music and effects platform independent in your own applications, without having to worry about the existing sound hardware and its control. A music file can contain several pieces of music, also called songs, and an effect file can contain a collection of effects.

Two different types of sound hardware are supported, PSG-based ("chip music") and wavetable-based (modern PCM technology). PSG sound can be played directly by almost all supported SymbOS platforms using the internal AY chip or similar hardware; wavetable music requires an OPL4 sound card.

### Types of sound files

There are therefore four different types of sound files:

* Music collections for PSG devices ([SPM](Format-SPM-(SoundD-PSG-music)))
* Effect collections for PSG devices ([SPX](Format-SPX-(SoundD-PSG-effects)))
* Music collections for wavetable devices ([SWM](Format-SWM-(SoundD-Wave-music)))
* Effect collections for wavetable devices ([SWX](Format-SWX-(SoundD-Wave-effects)))

The handling of PSG effects and PSG songs is based on the Arkos Tracker 2 and its player, which is why they have to be created from Arkos Tracker files.

Wavetable-based effects are generated from WAV files, songs from MOD files known from the Amiga or from ScreamTracker 3 (S3M) files. The latter are converted into a proprietary optimized and compressed format.

## Conversion

The following describes how to create sound daemon files from the respective sources, which can then be used for your own applications.
Please download the Sound Daemon conversion package here:

[![Download](https://img.shields.io/badge/Download-File-blue)](https://raw.github.com/Prodatron/symsys-sounddaemon/main/convert/convert.zip)
[Sound Daemon conversion tools](https://raw.github.com/Prodatron/symsys-sounddaemon/main/convert/convert.zip)

These scripts must be placed in the same directory as the sound files you want to convert.

### Creating PSG MUSIC collections

* create a song project with Arkos Tracker 2 (AT); create all the required songs in the same project by using the subsong function
* if you have the music pieces in different AT files, you can use the "[AKS_Merger](#merging-aks-files)" script to merge them into a single file ([see below](#merging-aks-files))
* save the song as an "AKS" file: "File" -> "Save song"/"Save song as..."
* convert the AKG file to an SPM file using the CONVERT_AKS.PY script:

```
python3 convert_aks.py [filemask].aks M
python3 convert_aks.py [filemask].aks M[number of subsongs]
```
The command line tools "SongToAkg.exe" and "zx0.exe" must be placed in the same directory. You can convert a single file or, by using a file mask, multiple files in batch mode.
* if the M option is specified without an additional number, only the first (main) song of an AKS file is converted to an SPM file
* if a number is appended to the M option (e.g. M3), all first [number] songs/subsongs of an AKS file are converted to an SPM file

The created SPM files can then be tested with the "soundt.exe" tool under SymbOS.

### Creating PSG EFFECT collections

* create a song with Arkos Tracker 2 (AT) and add all the instruments you want to use as effects
* the order of the instruments is the same as the order of the effects in the SPX file, with the first one starting with ID 0
* save the song as an "AKS" file: "File" -> "Save song"/"Save song as..."
* convert the AKS file into an SPX file using the CONVERT_AKS.PY script
```
python3 convert_aks.py [filemask].aks X
```
The command line tools "SongToSoundEffects.exe" and "zx0.exe" must be placed in the same directory. You can convert a single file or, by using a file mask, multiple files in batch mode.

The created SPX files can then be tested with the "soundt.exe" tool under SymbOS.

### Creating WAVETABLE MUSIC collections

* create one or more MOD or S3M music files using a compatible tracker
* MOD files with 15 and 31 instruments are allowed; 4 channels; an additional 4th or 5th octave is not recognized
* S3M files (ScreamTracker 3) with up to 8 PCM channels are allowed (since 11/2026, see below)
* name the files so that they are sorted alphabetically in the order you want them for the music collection; the first one starts with ID 0
* convert the files to a SWM file using the CONVERT_MOD.PY script:
```
python3 convert_mod.py [filemask].mod
python3 convert_mod.py [filemask].s3m
python3 convert_mod.py [filemask].mod fileout.swm
```
The file mask must contain all files that should be part of the music collection. Without output file name every file becomes one SWM; with output file name all files are merged into one collection (MOD and S3M mixable, collection gets 8 channels as soon as one file needs more than 4). The command line tool "zx0.exe" must be placed in the same directory.
* the created SWM files can then be tested with the "soundt.exe" tool under SymbOS.

S3M conversion rules:
* S3M order list with several parts (separated by end marker 255) -> one subsong per part
* instrument sample rate (C2SPD) -> transposition in halftones plus finetune; notes outside 8 SWM octaves clamped (warning)
* unsigned samples -> signed, 16 bit samples lose lower byte, stereo samples keep left channel, samples longer than 65532 bytes cut (warnings)
* volume column -> SWM note volume field (0-64 -> 31 steps), key off (^^) -> volume 0
* effects -> A speed (ticks), B jump (inside part), C break (row 0 only), D volume slide (DxF/DFy fine, Dxy with both nibbles = slide down y like ST3), E/F portamento (EFx/FFx fine, EEx/FEx extra fine rounded to fine slide), G, H, J, K, L, O sample offset (9xx), Q retrigger (volume change x ignored), R tremolo, S2/S3/S4/SB/SC/SD/SE (= E5/E4/E7/E6/EC/ED/EE), U fine vibrato (depth/4); ST3 effect memory (00 = last value) resolved by converter
* not supported (removed with warning) -> I tremor, S8/X panning, T tempo, V global volume, S1 glissando, SA stereo control, SF funk repeat
* tempo always 125 (50 ticks per second); module with other tempo plays slower or faster by the difference
* files written by ST 3.00 (or flag "ST3.00 volume slides") get SWM flag for volume slides on first tick
* Oxx behind loop start of looped sample -> own sample (rest from offset, then loop region), as ST3 plays it; Oxx beyond sample end -> plays from loop start (Sound Daemon), sample without loop stays silent
* Sound Daemon limits -> song, sample and pattern data max. 26.5K uncompressed (else MUSLOD reports "cpu memory full"); max. 64 pairs (sample, offset) for 9xx, they take wave IDs from effect range (64-127) while music is loaded

### Creating WAVETABLE EFFECT collections

* create one or more WAV sample files which you want to use in the effect collection
* WAV files must be mono and in PCM format; they can be both 8 or 16bit, but will always be downrendered to 8bit
* the minimum frequency is 3675 Hz, the maximum is 30863 Hz
* the maximum allowed size is 65535 bytes for 8bit samples and 131070 bytes for 16bit samples
* name the WAV files so that they are sorted alphabetically in the order you want them for the effect collection; the first one starts with ID 0
* convert the WAV file to a SWX file using the CONVERT_WAV.PY script:
```
python3 convert_wav.py [filemask].wav
```
The command line tool "zx0.exe" must be placed in the same directory. The file mask must contain all WAV files that should be part of the effect collection.
* the created SWX files can then be tested with the "soundt.exe" tool under SymbOS.

## Miscellaneous

### Merging AKS files

Arkos Tracker supports multiple subsongs in a single song file. However, it does not support adding an external song as a new subsong to an existing one, which would be very useful if you want to bundle different songs into a single song collection.

To achieve this, an additional script is included, AKS_MERGE.PY, which does exactly this task.
```
python3 aks_merge.py [filemask].aks [fileout].aks
```
This will merge all subsongs of the AKS files specified by the file mask into a new AKS file. Duplicate instruments will be removed to optimize size.

### Using Python

All scripts are written in Python, so to run and use them you need to have Python 3 installed on your computer. In many cases, modern installations should already have it. If not, it's easy: just download and install it, and that's all.

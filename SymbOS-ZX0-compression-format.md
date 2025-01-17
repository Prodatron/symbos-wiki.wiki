SymbOS supports the handling of compressed data on Kernel and File Manager level to keep files as short as possible.

For compressing data the "ZX0 data compressor" by Einar Saukas is used, see:
https://github.com/einar-saukas/ZX0
It provides one of the best combination of compression rate, low complexity and decompression speed. The rate is similiar to ZIP, the speed is one of the fastest on 8bit systems.

The SymbOS File Manager is able to handle compressed data blocks inside a file like it would be uncompressed data, which means, an app can read these blocks in the same transparent way like normal data. This is used in several SymbOS-specific file formats as well as for optional compressing of existing file types ([List of SymbOS related file types using compression](List-of-SymbOS-related-file-types-using-compression)).

The File Manager expects a compressed data block inside a file to be stored in the following way:
```
0000      1W    length of the following data block
                = 4 + 2 + length(non compressed data) + length(compressed data)

0000      4B    last 4 bytes of the data (not compressed)
0004      1W    size of non compressed part at the beginning (usually 0)
0006      ?B    non compressed part of the data (required e.g. for metadata etc.; usually empty)
????      ?B    compressed part of the data without the last 4 bytes
```
It is possible to store an amount of bytes at the beginning of the data block without compression. This makes it possible to read a part of the data from the file, e.g. metadata, without the need to uncompress the whole block. The last 4 bytes of the data have to be stored separately at
the beginning. This is necessary to be able to overlap compressed with uncompressed data during the uncompressing process, as compressed data has to end a few bytes behind the end of the uncompressed data.

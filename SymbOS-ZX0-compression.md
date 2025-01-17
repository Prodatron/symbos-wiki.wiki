SymbOS supports processing compressed data at the kernel and file manager level to keep files as short as possible.

For compressing data, the “ZX0 data compressor” by Einar Saukas is used, see:

https://github.com/einar-saukas/ZX0

It offers one of the best combinations of compression rate, low complexity and decompression speed. The rate is similar to ZIP, the speed is one of the fastest on 8-bit systems.

The SymbOS file manager can process compressed data blocks in a file like uncompressed data, meaning that an app can read these blocks in the same transparent way as normal data. This is used in several SymbOS-specific file formats as well as for optionally [compressing existing file types](#general-compression-header) ([List of SymbOS-related file types using compression](List-of-SymbOS--related-file-types-using-compression)).

The file manager expects a compressed data block within a file to be stored as follows:
```
0000      1W    length of the following data block
                = 4 + 2 + length(uncompressed data) + length(compressed data)

0000      4B    last 4 bytes of the data (uncompressed)
0004      1W    size of uncompressed part at the beginning (normally 0)
0006      ?B    non compressed part of the data (required e.g. for metadata etc.; normally empty)
????      ?B    compressed part of the data without the last 4 bytes
```
It is possible to store a number of bytes at the beginning of the data block without compression. This makes it possible to read part of the data from the file, e.g. metadata, without having to decompress the entire block. The last 4 bytes of the data must be stored separately at the beginning. This is necessary to allow overlap of compressed and uncompressed data during decompression, since the compressed data must end a few bytes behind the end of the uncompressed data.

### General compression header
Applications can support compression for existing non-SymbOS-specific files using the described format. Such files are stored with an additional header before the compressed data block.
```
0000      6W    "SymZX0"
0006      1W    length of the complete original uncompressed data
0008   ????B    compressed data block (see above)
```

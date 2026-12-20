# wmadecrypt

**offline windows media drm (wmdrm) recovery for personally protected wma files.**

for more info: see https://ayaanjm.com/wmadecrypt

wmadecrypt is a small, native command-line preservation utility program that restores supported `.wma` files affected by microsoft's old personalv2 copy-protection mechanism within windows media drm (wmdrm). 

## compatibility: will my file work?

`PersonalV2` is a label used in the license-acquisition url, not a guarantee of a single cryptographic format. different windows media versions can produce different kinds of personally protected files. this release recognizes **both tested 24-character kid shapes**: unpadded base64 and 22 base64 characters followed by `==`. the asf packet layout still has to match.

| input or feature | status |
| --- | --- |
| historical personalv2 wma with unpadded 24-character kid | supported, subject to packet-layout checks |
| single audio stream, fixed-size asf packets, one payload per packet | supported for the tested layout |
| personalv2 wma with 22 base64 characters followed by `==` | supported for the tested runtime 10.00.00.3650 rip; broader samples welcome |
| files with an extended drm encryption object | not supported |
| commercial windows media licenses, subscription services, playready and unrelated drm | not supported |
| wmv video or multiple audio/video streams | not supported |
| other asf packet layouts, fragmented or multiple payloads, unsupported audio scrambling | not supported |
| unprotected wma | you're silly! you don't need this program. |
| mp3, flac, wav, aac, mp4 and other non-asf formats | not supported |
| incomplete or damaged source files | some recoverable; missing bytes cannot be recreated |

## build from source

### linux

on debian or ubuntu, if you don't already have a compiler and make:

```sh
sudo apt install build-essential
```

```sh
make
make check
```

### windows

i've personally developed this in linux, but this can be ran on windows pretty easily with [chocolatey](https://chocolatey.org/install). open an administrator powershell terminal and install gcc, g++ and gnu make:

```powershell
choco install mingw make -y
```

from the source directory:
```powershell
make CC=gcc CXX=g++
make check
```

run it directly from powershell:

```powershell
.\wmadecrypt.exe --self-test
.\wmadecrypt.exe 'protected recording.wma' 'restored recording.wma'
.\wmadecrypt.exe 'C:\Music' 'C:\Music-restored'
```

## restore a recording

1. keep the original file, preferably in a separate backup. for safekeeping!
2. run the tool with the original filename first and the restored filename second.
3. open the restored file in a player that can decode wma audio and listen to the beginning, middle and end! hooray.

```sh
./wmadecrypt 'protected recording.wma' 'restored recording.wma'
```

if successful, the program prints the output path, packet count and processed payload byte count. the two files may have exactly the same size; this is intentional. the encrypted audio bytes and protection fields have changed, but the container structure has not been rebuilt.

### inspect a supported file

```sh
./wmadecrypt --key 'protected recording.wma'
```

this reports the kid and derived key information after header validation, without writing an audio file. it does not validate all audio packets. an unsupported header is rejected.

### recover a collection

```sh
# recover a folder into a separate output folder
./wmadecrypt '/path/to/music' '/path/to/restored-music'

# leave off the output path to create a sibling folder called music-restored
./wmadecrypt '/path/to/music'

# scan the current working directory and create its -restored sibling
/path/to/wmadecrypt .
```

artist and album subfolders are preserved, including names with spaces and unicode. the examples above use linux shell syntax; on windows, use `.\wmadecrypt.exe` with the same arguments and windows paths. the output root is created if necessary (its parent must already exist). the input and output trees must not overlap. symbolic links and windows junctions inside the input tree are not followed, and linked directories in the output tree are refused. other file extensions are ignored. existing output files are skipped rather than overwritten. files with no legacy encryption object are skipped if their headers otherwise pass the checks; unsupported or malformed files are reported as failures. neither is copied to the output.

one failed recording does not stop the rest. the final summary reports restored files, truncation warnings, skips and failures. a batch exits with status 1 if any file or directory operation failed, even if other files were successfully restored. otherwise it exits with status 0. a truncated result counts as restored with a warning, not as a complete reconstruction of missing audio. read the individual messages and keep the source files; the destination is not a full copy of your library.

## licensing and attribution

**GNU General Public License, version 3 or (at your option) any later version**, see the included [COPYING](COPYING) for the license text and [COPYING.LESSER](COPYING.LESSER) for the retained upstream terms. this license allows use, study, modification and redistribution, subject to its terms. if you distribute a modified GPL-covered program or a binary, observe the applicable source and notice requirements. the program is provided without warranty.

`cipher.c` adapts Reimar Doeffinger's 2007 `asfcrypt.c` implementation from ffmpeg, based on freeme/freeme2. the existing LGPL-2.1-or-later notice and attribution are retained in that module. the native adaptation uses its own byte-order helpers and rc4 implementation, the bundled des implementation, rewritten multiswap arithmetic and a synthetic test vector. the combined program is distributed under GPLv3-or-later, using the compatible later-version option for the LGPL code. the original module notices are not removed. this is not an ffmpeg-linked program.

the small sha-1, sha-256 and des implementations in `crypto/` are adapted from Brad Conte's [crypto-algorithms](https://github.com/B-Con/crypto-algorithms), released into the public domain by the author. `crypto/LICENSE` retains the upstream dedication and `crypto/README.md` records the upstream file identifiers and portability changes. the project remains GPL-3.0-or-later, with the existing LGPL module notices intact. these primitives are not intended for modern secure cryptography; they are here to reproduce the old format, not improve it. see also [ffmpeg's licensing page](https://ffmpeg.org/legal.html).

use the tool only where you have the necessary rights or authorization. legal rules concerning access controls and distribution vary; an open-source license does not grant rights to music or override anti-circumvention law. the project is not affiliated with microsoft. no proprietary microsoft dlls, drm stores or recovered recordings are bundled.



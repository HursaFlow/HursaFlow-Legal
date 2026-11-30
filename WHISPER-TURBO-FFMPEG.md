# HursaFlow – Whisper Turbo FFmpeg Licensing

## FFmpeg 8.1

The optional HursaFlow Whisper Turbo runtime uses shared libraries from FFmpeg, licensed under the GNU Lesser General Public License, version 2.1 or later (LGPL 2.1+).

- [FFmpeg project](https://ffmpeg.org/)
- [LGPL 2.1 license](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.en.html)
- [HursaFlow FFmpeg 8.1 source code and license materials](https://github.com/HursaFlow/HursaFlow-ThirdParty-Sources/releases/tag/ffmpeg-8.1-whisper)

Source commit:
`f1acb0a2666c78d92688f4c3d2803a132f5590f6`

## User rights and library replacement

Users retain their rights under the LGPL, including the applicable rights to modify and replace FFmpeg libraries and to reverse engineer for debugging such modifications.

The FFmpeg shared libraries are located in the `Python/FFmpeg/bin` directory of the installed Whisper Turbo component.

Before replacing libraries, close HursaFlow and preserve a copy of the original files. Replacement libraries must provide compatible interfaces and dependencies.

Modified libraries may affect functionality and are not guaranteed to be compatible with HursaFlow.

Nothing in the HursaFlow EULA restricts rights granted under the LGPL.

## Archive integrity

On November 30, 2026, the publicly downloaded Whisper Turbo archive was verified against the HursaFlow component manifest.

**Archive:** HursaFlow_WhisperTurbo_INT8_Runtime.zip

**Size:** 779520685 bytes

**SHA-256:**
`636C18CCBC5C5779190FA62977334A6E46991E5D2C222CE931AC6A25B759E8C8`

## Acknowledgements

This software is based in part on the work of the Independent JPEG Group.

FFmpeg remains the property of its respective copyright holders.

## Contact

HursaFlow@outlook.com

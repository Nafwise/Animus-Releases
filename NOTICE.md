# Notice - unlicensed software

**Copyright (c) 2025-2026 Nafwise. All rights reserved.**

Animus Pro - the program, and the installers and update files published in this repository's releases - is **unlicensed,
proprietary software**. No licence is granted, expressly or by implication, to copy, modify, merge, publish, distribute,
sublicense or sell any part of it, except as the third-party licences below allow for their own components. Being able to
download it is not permission to do any of those things. It is offered as-is, to try on your own PC, with no warranty of any kind.

## Third-party software

Animus Pro is built with, and carries, other people's software under their own licences. All of it, with each licence's full
text, is in **[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)** - the same file every install has in its folder. In short:

- **JUCE 9** (Copyright (c) Raw Material Software Limited), the framework the app is built on, used under a **JUCE Starter
  licence** (the JUCE 9 End User Licence Agreement). Inside the parts of JUCE the app uses: zlib, FLAC, Ogg Vorbis, libpng,
  HarfBuzz, SheenBidi, LunaSVG and PlutoVG - and this software is based in part on the work of the Independent JPEG Group.
- **Python**, and the packages frozen into the audio and AI engine - PyTorch, Demucs, librosa, NumPy, SciPy, FastAPI and the
  rest - each under its own licence (MIT, BSD, Apache-2.0, PSF and others), with PyInstaller's bootloader.
- **NVIDIA CUDA runtime libraries and cuDNN**, under NVIDIA's licence terms.
- **Microsoft Visual C++ runtime** files, redistributed under Microsoft's terms.
- **jsmediatags** (BSD-3-Clause) in the tablet remote's page, and **Inno Setup** for the installer.

## Your rights under those licences come first

Nothing in this notice limits the rights the third-party licences give you over their components. In particular, the
LGPL-licensed libraries - LAME (inside lameenc), libsndfile, libsoxr, and the GCC runtime pieces in NumPy's and SciPy's OpenBLAS -
each ship as a separate file the program loads: you may replace them with modified versions, and reverse engineer the program as
far as needed to debug such modifications. Their source, and that of the MPL-licensed parts (certifi, tqdm), is linked in
THIRD-PARTY-NOTICES.txt; on request, the exact source of the versions shipped will be provided - ask in this repository's
[issues](https://github.com/Nafwise/Animus-Releases/issues).

If Animus Pro is ever released under a licence, it will be stated here. Until then: all rights reserved.

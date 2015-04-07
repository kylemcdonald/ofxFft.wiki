Welcome to the ofxFft wiki!

**Install ofxFft in Windows - Codeblocks**

_Win ver: 7 - 64 Bits_

_Codeblocks ver: 13.12 - 32 Bits_

1. Download precompiled binaries from: http://www.fftw.org/install/windows.html. For my compiler version I needed the 32 bits one. 

2. Copy libfftw3-3f.dll in /bin folder (should be a way to tell the compiler to check in the lib that Kyle said, but not found yet). 

3. In codeblocks, go to Build options/linker settings and write there "fftw3f-3".

It should compile fine. 
### Eclipse IDE

1. Install [Eclipse IDE for Embedded C/C++ Developers](https://www.eclipse.org/downloads/packages/release/2022-06/r/eclipse-ide-embedded-cc-developers).
2. Use CMake to generate Eclipse Project (use GCC for example)
    ```bash
    $ $env:path+=';D:/v850-elf-gcc-win32-x64/bin'
    $ $env:path+=';C:/Program Files (x86)/Renesas Electronics/Programming Tools/Renesas Flash Programmer V3.08'
    $ v850-elf-gcc --version
    $ rfp-cli --version
    ```
    ```bash
    $ git clone https://github.com/mikisama/FreeRTOS_RH850
    $ # Eclipse has poor support if build directory is an subdirectory of the source directory.
    $ # So we create a build directory outside of the source directory.
    $ mkdir FreeRTOS_RH850_Eclipse_Build
    $ cd FreeRTOS_RH850_Eclipse_Build
    $ cmake -DCMAKE_TOOLCHAIN_FILE='cmake/gcc.cmake' -DCMAKE_BUILD_TYPE=Debug -G'Eclipse CDT4 - Ninja' ../FreeRTOS_RH850
    ```
3. Import `FreeRTOS_RH850_Eclipse_Build` to Eclipse workspace `(File->Import->General->Existing Projects into Workspace ...)`.

![build](images/eclipse_generate.webp)
![build](images/eclipse_build.webp)

Your workspace is ready!

`Ctrl+B` is the shortcut for building.

### Limit

Currently, Eclipse IDE has better intelligent hints support for GCC.

Using other toolchains may require manually add include paths and symbols for better intelligent hints support.

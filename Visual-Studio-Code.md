### Visual Studio Code

1. Install [VSCode](https://code.visualstudio.com).
2. Start VSCode and install [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools).
3. Open project directory `(File->Open Folder ...)`.
4. Edit `.vscode/task.json`.
    ```json
    "options": {
        "env": {
            /* make sure your toolchain path is correct */
            "path": "D:/v850-elf-gcc-win32-x64/bin;C:/Program Files (x86)/Renesas Electronics/Programming Tools/Renesas Flash Programmer V3.08;${env:path}"
        }
    }
    ```
5. Run VSCode task `(Terminal->Run Task->CMake Generate->GCC->Debug)`.

![build](images/vscode_build.webp)
![intelligent](images/vscode_intelligent.webp)

Your workspace is ready!

`Terminal->Run Task->` and the `Build`, `Clean`, `Erase` and `Download` development commands are available.

`Ctrl+Shift+B` is the shortcut for building.

### Limit

Currently, VSCode has better intelligent hints support for GCC.

Using other toolchains may require manually editing the `c_cpp_properties.json` for better intelligent hints support.

# Compiling and Running

Iridium uses CMake 3.15 or higher. You can download CMake [here](https://cmake.org/download/).

Development and testing are done using the toolchain MinGW-w64 15.2.0. You can download MinGW [here](https://github.com/niXman/mingw-builds-binaries/releases), or directly use GCC, which you can download [here](https://gcc.gnu.org/).

# Project Structure

After downloading the latest version of Iridium (you can find releases [here](https://github.com/527-prizmatic/Iridium/releases/)) and extracting it to a clean folder, a few files and folders will appear to you.

* **`Iridium`** — This folder holds the engine's source code, and is also where you will write your project's code. It contains two subfolders: `include` for header files, and `src` for source files. So far each only contains engine files under a subfolder called `Iridium`.
* **`resources`** — Assets used by the engine as well as your game. It contains four subfolders: `models` for [VMF files](https://github.com/527-prizmatic/Iridium/wiki/VMF-models), `music` and `sounds` for audio assets, and `text` for text-specific .vmf files. The engine automatically searches in the subfolders for each asset type, so make sure to put them in the right place.
* **`tools`** — Contains two executable files, `IrSetup.exe` and `VmfEditor.exe`, as well as GCC runtime DLLs.
* **``** — The Iridium repository's readme, also containing a quickstart guide. Safe to delete.
* **``** and **``** are CMake files and should not be deleted or edited unless you know what you are doing.

To begin a new project, simply run `IrSetup.exe`. You will be prompted to choose a project name. Subfolders will be created with that name in `Iridium/include` and `Iridium/src`.

To begin coding your project, look into your project's include folder and search for a file called [`entry_state.hpp`](https://github.com/527-prizmatic/Iridium/wiki/The-state-machine).
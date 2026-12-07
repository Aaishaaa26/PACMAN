PAC-MAN PROJECT - BASIC SFML VERSION

MAIN FILE
- pacman.cpp          SFML graphical version (use this as the startup source file)
- pacman_console.cpp  Original console version kept as a backup

FILES THAT MUST STAY TOGETHER
- pacman.cpp
- game_font.ttf
- maze_list.txt
- maze1.txt through maze6.txt

CONTROLS
- Arrow keys or W/A/S/D: move Pac-Man
- Escape: close the game window

WHAT SFML ADDS
- A desktop game window
- Blue wall blocks, food pellets, a yellow Pac-Man and colored ghosts
- Level, score, food count and high-score information
- Keyboard input without typing a letter and pressing Enter

IMPORTANT
This project uses the SFML 2.x API (SFML 2.5 or 2.6), not SFML 3.
The SFML development libraries must be installed and linked on the computer
where the project is built. SFML is not bundled in this ZIP.

VISUAL STUDIO SETUP (SFML 2.6.x)
1. Download the SFML 2.6.x package that matches your Visual Studio version
   and architecture (normally 64-bit).
2. Extract SFML to a folder, for example C:\\SFML.
3. Open Project Properties and select All Configurations and x64.
4. C/C++ > General > Additional Include Directories:
   C:\\SFML\\include
5. Linker > General > Additional Library Directories:
   C:\\SFML\\lib
6. Linker > Input > Additional Dependencies, add:
   sfml-graphics.lib
   sfml-window.lib
   sfml-system.lib
7. For Debug configuration, use the matching debug libraries instead:
   sfml-graphics-d.lib
   sfml-window-d.lib
   sfml-system-d.lib
8. Copy the matching SFML DLL files from SFML\\bin into the folder containing
   the generated EXE (for example, x64\\Debug).
9. Set pacman.cpp as the startup source and build. Keep the maze files and
   game_font.ttf in the program's working directory.

MINGW / G++ EXAMPLE (SFML 2.x)
Adjust the SFML path and compiler flags for your installed MinGW package:

g++ -std=c++11 pacman.cpp -o pacman -IC:/SFML/include -LC:/SFML/lib \\
    -lsfml-graphics -lsfml-window -lsfml-system

Run pacman.exe from the folder containing maze_list.txt, maze1.txt ...
maze6.txt and game_font.ttf. The required SFML DLLs must be on the PATH or
beside pacman.exe.

NOTE
The source was updated for SFML 2.x, but this environment does not have SFML
installed, so an SFML-linked build could not be tested here. Install the
matching SFML package before compiling it in Visual Studio.

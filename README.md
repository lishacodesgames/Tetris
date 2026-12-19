# Tetris in Raylib, C++
![Latest Tag](https://img.shields.io/github/v/tag/lishacodesgames/Tetris?color=%237DBA84)
![Status Badge](https://img.shields.io/badge/Status-Complete-green) <br>

## Tech Stack
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![RayLib](https://img.shields.io/badge/RAYLIB-FFFFFF?style=for-the-badge&logo=raylib&logoColor=black)

## Overview
This is a simple, minimal game of Tetris implemented in Raylib, C++ with OOP. <br>

I made this game to practice Raylib with the crutches of a tutorial, but while trying to do as much as I can myself. <br>
It has Raylib as a submodule, thus there are no external dependencies. <br>
<br>
I had a lot of fun messing around with the code and the architecture! <br>
There is also an executable attached with the latest Release, if you want to test the game out :) <br>
Do let me know of your feedback if you do <br>

<br>

<img height="600" alt="MY TETRIS GAME" src="https://github.com/user-attachments/assets/8be9610a-1a4c-456a-b223-87118b9de09b" />
<img height="600" alt="Screenshot (22)" src="https://github.com/user-attachments/assets/41d288c3-b5fb-4147-b298-f2699a69014f" />

## Running cmake build
* Presets: Debug for details, Release for efficiency
* &nbsp; Builds Tetris executable in build\Debug or build\Release
* With terminal (configure, then build): <br>
```
cmake --preset Release
cmake --build --preset Release
```
* Or if you've got vscode and the cmake tools extension installed: <br>
&nbsp; 1. `ctrl/cmd + Shift + P` to open commands panel at the top <br>
&nbsp; 2. `CMake: Select Configure Preset` <br>
&nbsp; 3. `CMake: Configure` (usually vscode does this automatically once your preset is selected) <br>
&nbsp; 4. `CMake: Build` or `CMake: Build Target` <br>

and then
```bash
./build/Release/Tetris
```

or on Windows,
```bash
build\Release\Tetris.exe
```

Simple :D

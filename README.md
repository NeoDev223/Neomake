Neomake

Neomake is a lightweight C++ build system for Windows, inspired by CMake. It compiles and links C++ projects using MSVC (cl.exe) and supports incremental builds, multiple source files, and include directories.

Features

Builds C++ projects using MSVC

Incremental compilation (only recompiles changed files)

Supports multiple source files and include directories

Supports custom compiler flags

Clean command to remove object files and executables

Requirements

Windows

Visual Studio 2022 (or newer) with C++ workload installed

cl.exe and link.exe available (via Developer Command Prompt)

Setup

Open Developer Command Prompt for VS 2022 (or run vcvarsall.bat manually):

"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" x64


Clone or copy the Neomake folder:

C:\dev\neomake\
│   Neomake.exe
│   Build.txt
└───src\
    └───test.cpp


Compile Neomake.exe itself (if you’re building it from source):

cl /EHsc /std:c++20 /O2 main.cpp /FeNeomake.exe

Build.txt Format

Neomake reads a project file called Build.txt in the project directory. Example:

project TestProject
sources src/test.cpp
includes include
flags /EHsc /std:c++20 /O2
output Test.exe


Fields:

project → project name (metadata)

sources → space-separated list of source files

includes → include directories (space-separated)

flags → compiler flags (MSVC style, e.g., /EHsc /O2 /std:c++20)

output → name of the final executable

Usage

From the project directory containing Neomake.exe and Build.txt:

Build the project
Neomake.exe build


Compiles only changed files

Links them into the executable specified in Build.txt

Clean the project
Neomake.exe clean


Deletes all object files (.obj) and the executable

Example Project Structure
C:\dev\neomake\
│   Neomake.exe
│   Build.txt
└───src\
    └───test.cpp

Troubleshooting

Error: 'cl' is not recognized as an internal or external command

Fix: Open the Developer Command Prompt or run vcvarsall.bat first.

Error: Compilation or linking fails

Check that the paths in Build.txt are correct

Make sure MSVC flags match your compiler version

Future Features (Planned)

Subdirectory support

Debug/Release build types

Automatic header dependency tracking

Multiple projects support

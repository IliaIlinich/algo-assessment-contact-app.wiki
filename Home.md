# Contact App

This is my project for COM5013 Algorithms and Data Structures. It is a contacts app written in C++17 that stores encrypted contact details and uses a hash table, so any contact can be found almost instantly by its phone number, even with a million or more contacts in the database.

Each contact has a first name, surname, email, phone number and address. The phone number is used as the key, because it is unique for each person, which is the same way professional contact apps work.

## Features

- add, find and remove contacts by phone number
- phone numbers can be typed in any format (`+44 7786 579303`, `447786579303`, `+44-7786-579303` all find the same contact)
- every record is encrypted on disk and stays encrypted in memory, only the contact you look up gets decrypted
- duplicate phone numbers and contacts with empty fields are rejected
- if the contacts file has unencrypted rows (for example pasted from a csv), they get encrypted automatically on start
- vim-like terminal interface with command history, Tab completion and a scrollable log

## Pages

- [[Design Decisions]] - why I've chosen a hash table, FNV-1a, separate chaining and libsodium
- [[Development Log]] - how the project was built, step by step
- [[Testing]] - all test cases and the results of the 1,000,000 contact test
- [[AI Usage]] - which parts were made with AI and how

## Building

You need CMake, a C++17 compiler, libsodium and ncurses (on Windows PDCurses is downloaded automatically).

```
# macOS
brew install cmake libsodium pkg-config
# Ubuntu / Debian
sudo apt install cmake libsodium-dev libncurses-dev pkg-config
```

Then from the project folder:

```
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## Building on Windows

Windows has no ncurses, so CMake downloads and builds PDCurses by itself (it needs git for that). libsodium has to be installed first, there are two ways to do it.

### Option 1 - Visual Studio + vcpkg

You need Visual Studio (with "Desktop development with C++"), CMake and git.

Install vcpkg and libsodium once, in PowerShell:

```
git clone https://github.com/microsoft/vcpkg C:\vcpkg
C:\vcpkg\bootstrap-vcpkg.bat
C:\vcpkg\vcpkg install libsodium:x64-windows
```

Then from the project folder:

```
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build --config Release
```

Visual Studio puts the program into `build\Release`, so run it from the `build` folder so it still finds `../contacts.csv`:

```
cd build
Release\contact_app.exe
```

Tests:

```
ctest --test-dir build -C Release --output-on-failure
```

### Option 2 - MSYS2

Install [MSYS2](https://www.msys2.org), open the **MSYS2 UCRT64** terminal and install the tools:

```
pacman -S git mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja mingw-w64-ucrt-x86_64-pkgconf mingw-w64-ucrt-x86_64-libsodium
```

Then from the project folder, in the same terminal:

```
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
cd build
./contact_app.exe
```

### Windows notes

- Use Windows Terminal if possible, the interface uses Unicode box-drawing characters, PDCurses is built in wide mode so they show properly instead of `?`.
- The key file `contacts.csv.key` is made next to the contacts file on first run, same as on macOS and Linux.

## Running

```
cd build
./contact_app              # uses ../contacts.csv
./contact_app my_file.csv  # or any other file
```

On first run a new random key is made and saved next to the contacts file as `<file>.key`. Without this key the contacts can't be read, so don't lose it and never commit it (it is in `.gitignore`).

## Commands

| Command | What it does |
|---|---|
| `:add` | add a new contact, asks for each field |
| `:find <phone>` | look up a contact by phone number |
| `:remove <phone>` | delete a contact, asks to confirm first |
| `:count` | show how many contacts are loaded |
| `:clear` | clear the output log |
| `:help` | show the help |
| `:q` | quit |

Up/Down goes through command history, PgUp/PgDn scrolls the log, Tab completes commands and Esc cancels.

## Running the tests

```
ctest --test-dir build --output-on-failure
```

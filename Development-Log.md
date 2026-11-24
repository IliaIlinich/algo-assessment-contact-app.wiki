# Development Log

How the project was built, in the order it happened. Commit hashes are in brackets.

## 21 October - start
- Initial commit and the first `Contact` class with getters and setters (`f88cbf5`).

## 27 October - data structure and hash
- Reworked `Contact` from a class into a struct, removed empty database files (`e24fc4b`).
- Started `database.h` and renamed `contact` to `Contact`, so it's easier to see where it's a type and not an instance (`c953819`).
- Added the FNV-1a hash (`83aff61`).
- Made a test database of a million contacts and a function to load them into the table (`bf733d8`). This is where I picked 2^20 buckets, so the load is about 0.95 for a million records.

## 28 October - 1 November
- Added comments and fixed file paths so it also works on non-macOS devices (`6d8dcb0`).
- Added address to the contact data (`6387bf7`).

## 2 November - report
- Started the 1000 word report with the choice of topic and information about the project (`a2c7307`).

## 3 November - encryption
- Added encryption with libsodium (`ea82c04`). The phone number and the rest of the record are encrypted separately, so a lookup doesn't need the whole file decrypted. The lookup hashes the encrypted phone the user typed, so the unencrypted database is never kept in memory.
- Moved all contact functions from `main.cpp` into `Contact.cpp` / `Contact.h`.
- Contacts are now saved to the file and removed from it, instead of being lost when the program closes.
- Removed includes that weren't needed (`64b8446`).

## 9 - 10 November - interface
- Added comments to all functions (`5648e79`).
- Built the vim-like terminal interface with ncurses, added memory flushing and the help menu (`ef9b8d1`, `b5f9cde`). The interface was made with an AI agent setup, see [[AI Usage]].

## 15 November - Windows fix
- Fixed the interface on Windows, where box-drawing characters showed up as `?`. PDCurses is now built in wide (Unicode) mode (`a4b7593`).

## 24 November - testing
- Added 30 automated unit tests and a 1,000,000 contact scale test, registered with `ctest`, and documented them in `tests/README.md` (`430d15c`). See [[Testing]].

## Problems I ran into

- **Lookup on encrypted data** - with a random nonce, the same phone encrypts differently every time, so it couldn't be hashed to find its bucket. I fixed it by making the phone's nonce a keyed hash of the phone, so phones encrypt the same way every time while the rest of the record still uses a random nonce.
- **Same number typed differently** - `+44 7786 579303` and `447786579303` were treated as different contacts. `normalisePhone` now strips `+`, spaces and `-` before encrypting.
- **Removing on Windows** - C `rename` fails on Windows if the file already exists, so the temporary file couldn't replace the contacts file. Switched to `std::filesystem::rename`.
- **Windows console characters** - see 15 November above.

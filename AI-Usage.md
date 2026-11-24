# AI Usage

The assessment allows AI, so this page says honestly which parts of the project were made with AI and how.

## Written by me

All of the core logic:
- the `Contact` struct and its getters and setters
- the hash table (`vector<vector<string>>` with 2^20 buckets) and the choice of size
- the FNV-1a hash
- add, find and remove, including the duplicate check and collision handling
- the design of how encryption works with the lookup (hashing the encrypted phone)
- the 1000 word report's choices and reasoning

## Made with help from AI

**Encryption** - I had no experience with encryption libraries, so I used AI to help me work with libsodium (which functions to use, nonces, keys and base64 for storing in the csv).

**Terminal interface** - I had never worked with any GUI API, so I decided to make a text interface and used AI for it. I didn't just ask it to write code. I researched how to work with AI workflows properly and set up three agents: one for programming, one for testing and one for review. For each one I wrote its skills, a description of its role and a fixed set of files it could gather information from, including the documentation for ncurses. This way no extra information was being accessed and the work stayed efficient and error proof. The logic behind the interface is mine, the AI built the interface around it.

**Automated tests** - the test suite in `tests/` was written with AI. I checked that the tests match what the app is supposed to do, built and ran them, and they all pass.

**This wiki** - the wiki pages were written with AI from my code, commit history and report, then checked by me.

**Report** - AI helped me finish and edit the report, based on my draft and my code.

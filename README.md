# Castle BBS Software (Legacy)

This repository contains software I wrote over 30 years ago when I was a teenager, to run my BBS (**Castle BBS**). All code is written in Turbo Pascal and was used to manage various aspects of the BBS, especially in the context of the FidoNet network.

## Repository Structure and Module Descriptions

- **multiboard/**: Allows a sysop to offer access to different BBSes from a single phone number via a menu system.
  - `mboard2.pas`, `multiins.pas`, `mboard.txt`
- **cstlpost/**: Posts a message into a Hudson-format message base.
  - `cstlpost.pas`, `cstlpost.txt`
- **cstlfix/**: Similar to the Allfix program; performs automatic file searches on BBSes in the French FidoNet network.
  - `cstl11b.pas`, `cstl12b.pas`, `cs.cfg`
- **fdfax/**: Adds to FrontDoor the ability to notify about the arrival of a fax, including the time of reception.
  - `fdfax.pas`, `fdfax.txt`
- **hudson/hudson.pas**: Tests the format of a Hudson message base.

Each folder contains Pascal source files (`.pas`) and associated documentation or configuration files.

> **Note:** This code is provided as-is for historical and reference purposes.

# Project context for Claude

This file tells Claude where the project stands and what has been decided.
The technical protocol details are in `docs/PROTOCOL.md`; read it before
changing any protocol code.

## Goal

Programming support for the Baofeng DM-32UV DMR radio in CHIRP (kk7ds/chirp).
As of 2026-09 CHIRP had no DM-32UV support.

## Decisions made

- **Ship a standalone CHIRP driver module, not a fork.** CHIRP's developer mode
  (Help → Developer Mode) enables File → Load Module… and "Load module from
  issue", which load a single driver `.py` into stock CHIRP. We develop
  `baofeng_dm32uv.py` that way, then submit the same file upstream when it's solid.
  A fork was rejected because of the maintenance burden and low discoverability.
- **Build on CHIRP's `chirp/drivers/baofeng_uv17.py` / `baofeng_uv17Pro.py`.** They use
  the same `PSEARCH`/`PASSSTA`/`SYSINFO` handshake and the `FF FF FF FF 0C` magic.
  Differences: the DM-32UV sends no XOR cipher over the link (the CHIRP
  `tblEncrySymbol` keys aren't in the CPS), and it uses 4 KB `R`/`W` blocks
  with a tagged-page layout.
- **DMR scope:** CHIRP has no real DMR data model. Plan: analog channels in full;
  DMR channels with basics in the normal columns plus color code, timeslot and
  contact as per-memory extra settings; radio ID and basic settings on the
  Settings tab. Contacts, RX groups and zones are probably left out of the first version.
- **Never write the factory calibration area** or send `AT+...` commands.
- **Repo hygiene:** never commit the vendor CPS binary, the Ghidra project, or
  decompiled `.c` output (vendor copyright). Never commit radio dumps (radio ID
  and contacts are personal data). `.gitignore` enforces this. Licence: GPL-3.0.

## CHIRP upstream PR requirements (for later)

Test image in `tests/images/`, tests passing (`tox`), `MemoryMapBytes`, GPLv3,
commits rebased onto master with no merge commits, first line like
`dm32uv: Add Baofeng DM-32UV driver`, and a chirpmyradio.com issue referenced
as `Fixes #NNNN`.

## Status (2026-09-26)

- Protocol, page layout and the full channel record are documented in
  `docs/PROTOCOL.md`: from the CPS (Ghidra, `re/`) plus keypad tests on the radio
  (change one thing, read, `tools/dm32uv_diff.py`).
- Development is on a Debian laptop: FTDI cable on `/dev/ttyUSB0` (`ftdi_sio`; the
  first cable was a CH340, `ch341`), user in `dialout`, Python venv in `.venv` (pyserial, tox,
  CHIRP installed editable from `../chirp`, a clone of kk7ds/chirp). Ghidra
  12.1.4 in `~/ghidra_12.1.4_PUBLIC`. The extracted CPS installer is in the
  project folder (gitignored); `DMR CPS.exe` is file `16`, the English UI
  text is file `10`.
- **Use the FTDI cable** (FT231X, 0403:6015, `/dev/ttyUSB0`). The bit-7 errors of the
  first cable (CH340, 1 byte in 700 to 1 in 47) were the cable: the FTDI cable read 2 MB
  without an error (2026-10-02). Since then the driver reads each block once and treats any
  bad reply as an error (no retries except PSEARCH, at the maintainer's request), rejects
  implausible page tags and non-ASCII model IDs with cable advice (no USB-ID check, per kk7ds); each write
  is read back once and a mismatch stops the upload. Never send anything at a baud rate other
  than 115200: the radio hangs until power-cycled. After a normal session no power cycle is needed: the radio
  ends the session after 2 s idle and returns to its home screen by itself.
- **CHIRP driver works, download and upload** (`driver/baofeng_dm32uv.py`): a real
  download matched the read tool's dump byte for byte; upload writes only changed
  channel pages and verifies each (see PROTOCOL.md "First real edit"). It passes CHIRP's
  driver tests, flake8 and mypy (run from `../chirp` with the driver and an
  image symlinked into `chirp/drivers/` and `tests/images/`), and works in the
  stock CHIRP GUI as a loaded module (download tested there; upload not yet from the GUI).
- Tags 0x02 and 0x69 look like band limits and calibration. Never write them.

## Next steps

1. (Done: tones (CTCSS, DCS) and power uploaded from CHIRP and confirmed on the radio.)
   DMR fields mapped from the CPS and in the driver as extras chosen by name: TX contact
   (+0x2b → tag 0x67), RX group list (+0x1f → tag 0x0F), encryption key (+0x1e → tag
   0x10), time slot, all confirmed with an upload from the GUI. (Done: the driver works in the stock CHIRP GUI via
   Help → Developer Mode, File → Load Module; download and channel names as expected.)
2. Upload works and is enabled in the driver. Proven on the radio: a no-op write of
   page 0x13, then a rename via do_upload, with a full re-read differing from the
   backup (backup-2026-09-26/, all 200 pages) in only the 7 name bytes. Next: try an
   upload from the CHIRP GUI and editing tones on the radio. (Done: a channel appended past
   the count works; it only shows on the radio once it's in a zone.)
   Zones are CHIRP banks, with a spare "New zone" bank for creating the next zone (also
   proven on the radio). Proven on the radio: a channel added to a zone in the GUI's Banks tab and uploaded appeared correctly,
   and only the zone page changed. Upload from the GUI therefore works too.
3. Feature work follows `docs/ROADMAP.md` (ranked by value). Items 1-3 (radio IDs,
   contacts, RX groups on the Settings tab; TX contact from the 0x42/0x43 table) are
   implemented and verified on the radio (contact rename, RX group edit, radio ID choice).
   Items 4-5 done and verified on the radio. Item 6 (scan lists on the Settings tab,
   per-channel scan list, deleted channels removed from lists) implemented and
   simulator-tested, not checked on the radio. From here on the user has chosen to skip manual
   radio tests: rely on CPS/firmware analysis + tests/fake_dm32uv.py, and label features
   "not checked on a radio" in docs. Item 7 (common radio settings, tag 0x04) done the same
   way. Item 9 (zone management on the Settings tab) done. Item 8 skipped (needs a .048
   tester). Item 10 done per docs/PLAN.md (2026-09-27): review fixes (Phase 0), APRS,
   DTMF, two-tone, five-tone; passwords skipped by the user's decision (CHIRP can't
   enter them; the driver refuses radios with a read or write password). BDC1200 and
   roaming (tags 0x65/0x66) not handled. Item 11 done: model ID DP570UV checked in
   detect_from_serial and before every transfer; untested firmware logs a warning.
   Method: CPS accessors (`re/BufRefs.java`, `re/DecompRefs.java`) plus control labels from
   each dialog's DDX function (`re/DecompCallers.java DDX_Control <member offsets>`, then
   the control ID minus 1 in the language file's [Resource]). Ghidra prints some member
   offsets in decimal (e.g. 800 for 0x320), so pick hex markers for the search.
4. Upstream: prepared. Branch `dm32uv` in `../chirp` (one commit by chaffed, driver +
   synthetic image from `tools/make_test_image.py` + tester line; tox style/unit/driver
   pass). It references the existing issue #11840 ("New Model: Baofeng DM-UV32").
   Texts in `docs/upstream/`: the PR description, and a comment for #11840 to post after
   the PR is open. **PR opened 2026-09-27: https://github.com/kk7ds/chirp/pull/1656**
   (fork chaffed/chirp, branch dm32uv). **Merged 2026-10-14** (832d349) after two review
   rounds (KenwoodToneModel, static memory format, no retries, no CH340 port inspection).
   Bug https://chirpmyradio.com/issues/12652 (Windows + FTDI cable, random "Bad reply"):
   the driver set the port timeout before every read, which reconfigures the port on
   Windows. Fix (the port timeout is set once per transfer, `LINK_TIMEOUT` = 5 s, and
   each reply is one `read(n)`; kk7ds asked for this instead of a read loop) is **PR
   #1703** (branch
   `dm32uv-port-timeout`, "Related to", not "Fixes", until the reporter confirms; CI green).
   The reply for the bug is in `docs/upstream/issue_12652.md`; the user posts it.
   New fixes go on new branches from `origin/master`.
   Publish as "chaffed" only (see memory), never a real name.
5. Firmware upgrade (2026-10-29): the CPS's flashing protocol is documented in PROTOCOL.md
   "Firmware upgrade protocol" from static analysis only (custom `R`/`M`/`E`/`1` handshake,
   then YMODEM-1K with CRC-16/XMODEM at 115200; file = 256-byte ID header + raw image). The
   bootloader is not in the firmware file, so no read-back is known and .047 cannot be saved.
   Agreed with the user: analysis first. **Nothing is sent to a radio in upgrade mode, and no
   flashing tool is written, without the user's explicit OK.** `re/ListFuncs.java` lists the
   functions in an address range (how the dialog's handlers were found).
6. .047 vs .048 (2026-10-29, PROTOCOL.md "Firmware .048 compared with .047"): from the
   #12652 reporter's trace and image, only the digital contact database area changed
   (V9 gone, V15 enlarged, V16 = 150000); codeplug layout, page tags and the driver's
   parsing are unchanged. Found and fixed on the way: names must be cut at the first NUL
   (the CPS leaves stale bytes after it; `_cut()`, test 41). Upload on .048 not checked.
   The reporter's image and trace are personal data: scratchpad only, never in the repo.
7. Airband (2026-11-29): a user's paste from CHIRP's aviation list was refused (driver
   had no 100-136 MHz band, no AM). From the CPS: AM receive only for RX 100-136 MHz, no
   AM bit, TX stored as 400.000 MHz, allowed only if bit 0x04 of V-blob byte 0x20 is set
   (PROTOCOL.md "Airband"). Driver patched (AM, TX off, Forbid TX on channels CHIRP moves
   into the airband; test 42) but **not checked on a radio**: hardware out of reach, so
   the reporter is asked to test (`docs/upstream/issue_airband.md`). Open: does the
   firmware refuse PTT on airband channels? Not yet upstream; the `_cut()` fix (item 6)
   isn't upstream either, and upstream's zone-rename fix `97e61a6` isn't in this repo.

## Firmware notes

The radio firmware (Baofeng's download, gitignored like the CPS) is unencrypted C-SKY
code at `0x300c000`. csky-elf binutils 2.44 is built in `~/opt/csky`, and
`re/fw_disasm.sh` disassembles it. Protocol handler: `0x3029438`. Write semantics and the
rules they imply are in PROTOCOL.md "Radio firmware". The radio must stay on firmware .047.

## Analysis notes

Key CPS functions: `0x44a210` is the codeplug read/write worker (found via the
Program → Read/Write menu IDs 32778/32779 → message map → dialog). Serial
helpers: `0x48f570` send(buf, len, delay_ms, bytewise), `0x48f630`
recv(buf, len, timeout_ms), `0x48f400` open. Ghidra's auto-analysis misses
much of the code; `re/MakeFuncs.java` creates functions at given entry points.
The stack probe at `0x4b7320` needs the `alloca_probe` call fixup, which
`Decomp.java` applies, or the decompiled output is garbage.

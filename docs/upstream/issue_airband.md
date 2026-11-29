# Airband channels refused on paste (chirpmyradio report, 2026-11-28)

Report: pasting from CHIRP's "US Aviation Frequencies" into a DM-32UV image was refused
with "Frequency ... is out of supported ranges 136-174MHz, 400-480MHz", although the
radio already had airband channels made with the vendor CPS. The driver had no airband
band and no AM mode, and showed the CPS's airband channels as FM, split to 400 MHz. See
PROTOCOL.md "Airband" and the V blob notes.

Not checked on a radio (mine is out of reach), so the reply asks the reporter to test
the driver from the `airband` branch of chaffed/CHiRP-DM32UV-Support. Replace NNNNN with
the issue number before posting.

---

## Reply on chirpmyradio.com #NNNNN

Hi, I'm the author of the DM-32UV driver. Thanks for the report and the debug files.
They showed exactly what went wrong, so no need to feel dejected: it was the driver, not
you.

The driver only knew the radio's transmit bands (136-174 and 400-480 MHz), so CHIRP
refused anything below 136 MHz. Your files also showed that the radio itself is fine with
airband: the channels you made with the Baofeng software are there, and the driver
displayed them wrongly as FM with a split to 400 MHz. The Baofeng software makes every
channel from 100 to 136 MHz an AM receive-only channel, and it stores 400.000 MHz as a
placeholder transmit frequency.

I've put a fixed driver on GitHub. It accepts 100-136 MHz, shows those channels as AM with
transmit off, and writes them the way the Baofeng software does. As an extra safety
measure it also turns on "Forbid TX" for channels that CHIRP puts in the airband. My
radio and programming laptop aren't with me at the moment, so I can't try it on a real
radio myself. Could you test it for me?

1. Keep a copy of your current image (you already have one saved), so you can go back.
2. Download the driver file (right-click, Save link as):
   https://raw.githubusercontent.com/chaffed/CHiRP-DM32UV-Support/airband/driver/baofeng_dm32uv.py
   It must be saved as `baofeng_dm32uv.py`, not `.txt`.
3. In CHIRP, turn on Help → Developer Mode and restart CHIRP.
4. File → Load Module, and pick the file you saved. CHIRP warns that you're loading a
   module; that's expected. The module stays loaded until you close CHIRP, so repeat
   this step each time you start CHIRP for testing.
5. Download from the radio. Your existing airband channels should now show mode AM and
   duplex "off" instead of FM and "split".
6. Open the US Aviation list again and copy a few channels (121.500 Guard is a good one)
   into empty rows of the DM-32UV tab. If CHIRP warns that the radio only receives
   below 136 MHz, that's expected; accept it and the channels should go in as AM.
7. Add the new channels to a zone on the Banks tab (the radio only shows channels that
   are in a zone), then upload to the radio.
8. On the radio, check that a pasted channel shows up, receives AM (tower, ATIS or ground
   traffic), and that your own airband channels still work as before.
9. Optional, only if you're comfortable with it: on one of the pasted channels, tap PTT
   for a moment. The radio should refuse to transmit, because "Forbid TX" is on. Please
   don't try PTT on the channels made with the Baofeng software.

Whether it works or not, please do Help → Report or update a bug → Existing bug NNNNN
afterwards, so I get the log and the image.

One more thing from your files: your radio has firmware DM32.01.01.046, and I developed
the driver on .047. Nothing in your files suggests that matters, but it's useful to know.

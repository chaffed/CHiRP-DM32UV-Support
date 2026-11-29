# Airband channels refused on paste (chirpmyradio report, 2026-11-28)

Report: pasting from CHIRP's "US Aviation Frequencies" into a DM-32UV image was refused
with "Frequency ... is out of supported ranges 136-174MHz, 400-480MHz", although the
radio already had airband channels made with the vendor CPS. The driver had no airband
band and no AM mode, and showed the CPS's airband channels as FM, split to 400 MHz. See
PROTOCOL.md "Airband" and the V blob notes.

Not checked on a radio (mine is out of reach), so the reply asks the reporter to test
the driver from the `airband` branch of chaffed/CHiRP-DM32UV-Support. Replace NNNNN with
the issue number before posting.

The reply below is for chirpmyradio.com (Redmine, CommonMark/GFM): one line per
paragraph so it renders the same whether or not the site turns line breaks into `<br>`,
`#NNNNN` so Redmine links the issue, and a `[!WARNING]` alert. Paste everything after
the line below.

---

Hi, I'm the author of the DM-32UV driver. Thanks for the report and the debug files. They showed exactly what went wrong, so no need to feel dejected: it was the driver, not you.

The driver only knew the radio's transmit bands (136-174 and 400-480 MHz), so CHIRP refused anything below 136 MHz. Your files also showed that the radio itself is fine with airband: the channels you made with the Baofeng software are there, but the driver displayed them wrongly as FM with a split to 400 MHz.

I've put a fixed driver on GitHub. It accepts 100-136 MHz as AM receive-only channels, stored the way the Baofeng software stores them, and turns on "Forbid TX" for airband channels CHIRP creates. My radio isn't with me at the moment, so could you test it for me?

Fixed driver: [CHiRP-DM32UV-Support, airband branch](https://github.com/chaffed/CHiRP-DM32UV-Support/tree/airband)

**Download**

1. On that page, open the `driver` folder and click `baofeng_dm32uv.py`.
2. Click the download button (the arrow icon, "Download raw file") at the top right of the file. Keep the name `baofeng_dm32uv.py`.

**Load it in CHIRP**

1. Help → Developer Mode, then restart CHIRP.
2. File → Load Module, and pick the downloaded file. CHIRP warns about loading a module; that's expected. Repeat this each time you start CHIRP, as it's only loaded until CHIRP closes.

**Test**

Keep a copy of your current image first, so you can go back.

1. Download from the radio. Your existing airband channels should now show AM and duplex "off".
2. Copy a few channels from the US Aviation list (121.500 Guard is a good one) into empty rows. If CHIRP warns that the radio only receives below 136 MHz, accept it.
3. Add them to a zone on the Banks tab (the radio only shows channels in a zone), then upload.
4. On the radio, check the new channels receive AM (tower, ATIS, ground) and your own airband channels still work.
5. Optional: on a new channel, tap PTT briefly; the radio should refuse to transmit.

> [!WARNING]
> Please don't try PTT on the airband channels made with the Baofeng software. They may not have "Forbid TX" set, and I don't yet know whether the radio blocks transmit on them.

Whatever the result, please do Help → Report or update a bug → Existing bug #NNNNN afterwards, so I get the log and the image.

One more thing from your files: your radio has firmware DM32.01.01.046, and I developed the driver on .047. Nothing in your files suggests that matters, but it's useful to know.

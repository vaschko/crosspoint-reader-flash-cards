# CrossPoint Reader

Firmware for the **Xteink X4** e-paper display reader (unaffiliated with Xteink).
Built using **PlatformIO** and targeting the **ESP32-C3** microcontroller.

CrossPoint Reader is a purpose-built firmware designed to be a drop-in, fully open-source replacement for the official 
Xteink firmware. It aims to match or improve upon the standard EPUB reading experience.

![](./docs/images/cover.jpg)

## Motivation

E-paper devices are fantastic for reading, but most commercially available readers are closed systems with limited 
customisation. The **Xteink X4** is an affordable, e-paper device, however the official firmware remains closed.
CrossPoint exists partly as a fun side-project and partly to open up the ecosystem and truly unlock the device's
potential.

CrossPoint Reader aims to:
* Provide a **fully open-source alternative** to the official firmware.
* Offer a **document reader** capable of handling EPUB content on constrained hardware.
* Support **customisable font, layout, and display** options.
* Run purely on the **Xteink X4 hardware**.

This project is **not affiliated with Xteink**; it's built as a community project.

## Features & Usage

- [x] EPUB parsing and rendering (EPUB 2 and EPUB 3)
- [x] Image support within EPUB
- [x] Saved reading position
- [x] File explorer with file picker
  - [x] Basic EPUB picker from root directory
  - [x] Support nested folders
  - [ ] EPUB picker with cover art
- [x] Custom sleep screen
  - [x] Cover sleep screen
- [x] Wifi book upload
- [x] Wifi OTA updates
- [x] KOReader Sync integration for cross-device reading progress
- [x] Configurable font, layout, and display options
  - [ ] User provided fonts
  - [ ] Full UTF support
- [x] Screen rotation
- [x] Flashcards with SM2++ spaced repetition (study `.txt` decks from the SD card)

Multi-language support: Read EPUBs in various languages, including English, Spanish, French, German, Italian, Portuguese, Russian, Ukrainian, Polish, Swedish, Norwegian, [and more](./USER_GUIDE.md#supported-languages).

See [the user guide](./USER_GUIDE.md) for instructions on operating CrossPoint, including the
[KOReader Sync quick setup](./USER_GUIDE.md#367-koreader-sync-quick-setup).

For more details about the scope of the project, see the [SCOPE.md](SCOPE.md) document.

## Flashcards

CrossPoint includes a built-in flashcard study mode with **SM2++ spaced repetition**, intended for vocabulary practice
and other prompt/answer drills. Open it from the **Flashcards** entry on the home screen.

### Adding decks

1. Create a directory called `/flashcards/` at the root of the SD card.
2. Drop one or more `.txt` files into it. One card per line, with the prompt and answer separated by a **tab**
   (or a comma as fallback). Lines starting with `#` are treated as comments. UTF-8 is supported.

Example `vocab.txt`:

```
# German basics
Haus	house
Buch	book
Schule	school
```

Files are loaded in natural alphanumeric order (`chapter2.txt` before `chapter10.txt`), and cards within a file are
loaded in file order. Duplicate cards (same prompt+answer hash) are skipped. Up to **900 cards** total are kept in
memory; anything beyond that is ignored with a warning on the start screen.

### Studying

The start screen shows your total card count, how many are memorized, and a `+`/`-` control to pick the on-card text
size (Small / Medium / Large). Press **Confirm** to enter study mode.

In study mode each card is drawn one at a time. Cards are grouped into rolling **batches of 20** and within a batch
the next card to show is chosen by SM2++ due time, so the cards you struggle with come back sooner.

| Button   | Start screen | Study mode                    |
|----------|--------------|-------------------------------|
| Confirm  | Begin study  | Rate **Hard** (struggled)     |
| Left     | Text size −  | Rate **Good** (got it)        |
| Right    | Text size +  | Rate **Easy** (knew it cold)  |
| Up/Down  | —            | Flip the card (prompt/answer) |
| Back     | Home         | Home (also hold ~1 s)         |

### Algorithm

The scheduler is **SM2++** (a SuperMemo 2 variant) with learning steps of **1, 8, and 48** review-units, an ease range
of **1.30–3.00**, and a maximum review interval of **4096** units. A small deterministic fuzz factor is added to mature
intervals to keep cards from piling up on the same day.

### Progress storage

Per-card progress (review counts, ease factor, interval, due time, current batch) is persisted to the SD card at
`/.crosspoint/flashcards_global.bin` and saved after every rating, so you can power off mid-session without losing
state. The file is shared across all decks — cards are identified by a hash of their prompt+answer, so editing a
card's text effectively creates a new card with fresh progress.

To wipe progress entirely, delete `/.crosspoint/flashcards_global.bin`. Your `.txt` files are never modified.

## Installing

### Web (latest firmware)

1. Connect your Xteink X4 to your computer via USB-C and wake/unlock the device
2. Go to https://xteink.dve.al/ and click "Flash CrossPoint firmware"

To revert back to the official firmware, you can flash the latest official firmware from https://xteink.dve.al/, or swap
back to the other partition using the "Swap boot partition" button here https://xteink.dve.al/debug.

### Web (specific firmware version)

1. Connect your Xteink X4 to your computer via USB-C
2. Download the `firmware.bin` file from the release of your choice via the [releases page](https://github.com/crosspoint-reader/crosspoint-reader/releases)
3. Go to https://xteink.dve.al/ and flash the firmware file using the "OTA fast flash controls" section

To revert back to the official firmware, you can flash the latest official firmware from https://xteink.dve.al/, or swap
back to the other partition using the "Swap boot partition" button here https://xteink.dve.al/debug.

### Command line (specific firmware version)

1. Install [`esptool`](https://github.com/espressif/esptool) :
```bash
pip install esptool
```
2. Download the `firmware.bin` file from the release of your choice via the [releases page](https://github.com/crosspoint-reader/crosspoint-reader/releases)
3. Connect your Xteink X4 to your computer via USB-C.
4. Note the device location. On Linux, run `dmesg` after connecting. On MacOS, run :
```bash
log stream --predicate 'subsystem == "com.apple.iokit"' --info
```
5. Flash the firmware :
```bash
esptool.py --chip esp32c3 --port /dev/ttyACM0 --baud 921600 write_flash 0x10000 /path/to/firmware.bin
```
Change `/dev/ttyACM0` to the device for your system.

### Manual

See [Development](#development) below.

## Development

### Prerequisites

* **PlatformIO Core** (`pio`) or **VS Code + PlatformIO IDE**
* Python 3.8+
* USB-C cable for flashing the ESP32-C3
* Xteink X4

### Checking out the code

CrossPoint uses PlatformIO for building and flashing the firmware. To get started, clone the repository:

```
git clone --recursive https://github.com/crosspoint-reader/crosspoint-reader

# Or, if you've already cloned without --recursive:
git submodule update --init --recursive
```

### Flashing your device

Connect your Xteink X4 to your computer via USB-C and run the following command.

```sh
pio run --target upload
```
### Debugging

After flashing the new features, it’s recommended to capture detailed logs from the serial port.

First, make sure all required Python packages are installed:

```python
python3 -m pip install pyserial colorama matplotlib
```
after that run the script:
```sh
# For Linux
# This was tested on Debian and should work on most Linux systems.
python3 scripts/debugging_monitor.py

# For macOS
python3 scripts/debugging_monitor.py /dev/cu.usbmodem2101
```
Minor adjustments may be required for Windows.

## Internals

CrossPoint Reader is pretty aggressive about caching data down to the SD card to minimise RAM usage. The ESP32-C3 only
has ~380KB of usable RAM, so we have to be careful. A lot of the decisions made in the design of the firmware were based
on this constraint.

### Data caching

The first time chapters of a book are loaded, they are cached to the SD card. Subsequent loads are served from the 
cache. This cache directory exists at `.crosspoint` on the SD card. The structure is as follows:


```
.crosspoint/
├── epub_12471232/             # Each EPUB is cached to a subdirectory named `epub_<hash>`
│   ├── progress.bin           # Stores reading progress (chapter, page, etc.)
│   ├── cover.bmp              # Book cover image (once generated)
│   ├── book.bin               # Book metadata (title, author, spine, table of contents, etc.)
│   └── sections/              # All chapter data is stored in the sections subdirectory
│       ├── 0.bin              # Chapter data (screen count, all text layout info, etc.)
│       ├── 1.bin              #     files are named by their index in the spine
│       └── ...
│
├── epub_189013891/
│
└── flashcards_global.bin      # SM2++ progress for every card seen (see "Flashcards" above)
```

Deleting the `.crosspoint` directory will clear the entire cache. 

Due the way it's currently implemented, the cache is not automatically cleared when a book is deleted and moving a book
file will use a new cache directory, resetting the reading progress.

For more details on the internal file structures, see the [file formats document](./docs/file-formats.md).

## Contributing

Contributions are very welcome!

If you are new to the codebase, start with the [contributing docs](./docs/contributing/README.md).

If you're looking for a way to help out, take a look at the [ideas discussion board](https://github.com/crosspoint-reader/crosspoint-reader/discussions/categories/ideas).
If there's something there you'd like to work on, leave a comment so that we can avoid duplicated effort.

Everyone here is a volunteer, so please be respectful and patient. For more details on our governance and community 
principles, please see [GOVERNANCE.md](GOVERNANCE.md).

### To submit a contribution:

1. Fork the repo
2. Create a branch (`feature/dithering-improvement`)
3. Make changes
4. Submit a PR

---

CrossPoint Reader is **not affiliated with Xteink or any manufacturer of the X4 hardware**.

Huge shoutout to [**diy-esp32-epub-reader** by atomic14](https://github.com/atomic14/diy-esp32-epub-reader), which was a project I took a lot of inspiration from as I
was making CrossPoint.

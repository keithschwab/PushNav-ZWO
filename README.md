# PushNav-ZWO

**PushNav plate-solving push-to, with support for ZWO ASI astronomy cameras.**

This is a modified version of [PushNav](https://github.com/meridianfield/pushnav)
by Arun Venkataswamy, a plate-solving push-to system for manual telescopes.
Stock PushNav uses a small USB camera (Waveshare OV9281 with a 25 mm M12
lens). This version adds support for **ZWO ASI cameras**, so a camera you
may already own for astrophotography can be the finder.

It was developed and field-tested with a **ZWO ASI585MC on an Askar FMA135**
(135 mm f/4.5 astrograph, 4.7° × 2.7° field) on an Apple Silicon Mac, from
a Bortle 9 suburban sky.

Everything else (sync, calibration, push directions, Stellarium and
SkySafari integration, the What to See catalog) is PushNav's; see
[PushNav's documentation](https://meridianfield.github.io/pushnav) and the
original README in [`README-pushnav.md`](README-pushnav.md).

---

## Requirements

- **Apple Silicon Mac** (M-series) running **macOS 15 or later**.
  ZWO's camera library needs macOS 15. Intel Macs and Windows aren't
  packaged yet; Linux and Raspberry Pi notes are in [`docs/zwo.md`](docs/zwo.md).
- **A ZWO ASI camera** on USB (a USB 3 port is best). Tested: ASI585MC.
- **A lens or small scope whose focal length you know.** The star
  databases cover horizontal fields of **3.7°–5.4°** and **7°–10°**. For
  the ASI585MC (binned 2×2), that means focal lengths of about **120–170 mm**
  or **65–90 mm**.
- **Internet for the one-time setup** (a few hundred MB of downloads) and
  about 1 GB of disk space.

---

## Install (one time)

1. **Download and unzip** `PushNav-ZWO.zip`, and put the `PushNav-ZWO` folder
   wherever you want to keep it (for example on the Desktop).

2. **Open Terminal** and run the setup, using the folder's actual location:

   ```bash
   cd ~/Desktop/PushNav-ZWO
   bash scripts/setup_zwo_mac.sh
   ```

   The default lens is 135 mm. For a different focal length, put it in
   front, for example `FOCAL_LENGTH=180 bash scripts/setup_zwo_mac.sh`.

   The setup takes 5–15 minutes. It:
   - clears macOS's download-quarantine flag on the folder and signs the
     ZWO camera library for your Mac;
   - installs [uv](https://docs.astral.sh/uv/) if needed, then Python 3.12
     and PushNav's packages in a private `.venv` folder (nothing
     system-wide);
   - builds the narrow-field star database (about 200 MB, about a minute);
   - sets PushNav to use the ZWO camera and your focal length;
   - lists the ZWO cameras it can see.

3. **Optional: add a Desktop icon.**

   ```bash
   bash scripts/make_mac_launcher.sh
   ```

   This creates **PushNav ZWO** on your Desktop. If you move the folder
   later, run it again.

---

## Check the camera

Plug the camera in, quit ASIStudio, SharpCap or NINA (only one program can
use the camera at a time), and from the PushNav-ZWO folder run:

```bash
.venv/bin/python -m evf.camera.zwo_server --selftest 5
```

You should see the camera's name, five frames and `saved zwo_selftest.jpg`.
The image is processed for the night sky, so it looks dark in daylight.
Under the stars, add `--fov 4.72` (your field width in degrees) and it
plate-solves the last frame too.

---

## Launch

Double-click **PushNav ZWO** on the Desktop, or in Terminal:

```bash
cd ~/Desktop/PushNav-ZWO
bash scripts/run_zwo_mac.sh
```

Keep the Terminal window open while you observe; closing it quits PushNav.
To use PushNav from a phone or tablet browser instead of the Mac's window,
add `--no-window`.

---

## Using it

- **Camera settings.** The Camera panel starts at **250 ms exposure** and
  the gain ZWO's SDK reports as lowest read noise. In tests on real
  ASI585MC + FMA135 frames from a Bortle 9 sky, 0.1–0.5 s exposures
  plate-solved reliably.
- **Sync and tracking.** Same as stock PushNav: point at a bright star,
  centre it in the eyepiece, and sync. See
  [`docs/using-pushnav.md`](docs/using-pushnav.md).
- **Stellarium** (sky chart with a live telescope crosshair). Enable the
  *Telescope Control* plugin, then add a telescope: *External software or
  a remote computer*, host `localhost`, port `10001`, coordinates
  **J2000**. Full steps: [`docs/stellarium-setup.md`](docs/stellarium-setup.md).
- **SkySafari** on a phone (same Wi-Fi). Set Scope Type to *Meade LX200
  Classic* and Mount Type to *AltAz GoTo*, then enter the Mac's IP address
  (shown in PushNav's Telescope Control panel) and port `4030`. Full steps:
  [`docs/skysafari-setup.md`](docs/skysafari-setup.md).

### Changing the lens or camera

```bash
.venv/bin/python scripts/zwo_configure.py --focal-length 180   # new focal length
.venv/bin/python scripts/zwo_configure.py --fov 4.72           # or the field width in degrees
.venv/bin/python scripts/zwo_configure.py --uvc                # back to the stock OV9281 camera
.venv/bin/python scripts/zwo_configure.py --show               # current settings
```

Settings live in `~/Library/Application Support/ElectronicViewfinder/config.json`.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| `No ZWO camera found` | Check the cable and use a USB 3 port. Quit any other camera program. Run `.venv/bin/python -m evf.camera.zwo_server --list`. |
| `zsh: command not found: uv` after setup | You don't need `uv` after setup: use `bash scripts/run_zwo_mac.sh` or `.venv/bin/python …` as shown above. |
| It won't plate-solve | Check focus, then the focal length (`zwo_configure.py --show`), then try a longer exposure. Look at the end of the log: `tail -100 ~/Library/Application\ Support/ElectronicViewfinder/logs/evf.log` |
| macOS refuses to load `libASICamera2.dylib` | Run the setup again; it re-signs the library and clears the quarantine flag. |

---

## What changed from PushNav

Modified in November 2026, starting from PushNav commit `4f563af`. The full
diff is in [`ZWO_CHANGES.patch`](ZWO_CHANGES.patch), and the design is in
[`docs/zwo.md`](docs/zwo.md).

- **ZWO camera server** (`python/evf/camera/zwo_server.py`, `asi.py`): drives
  ZWO cameras through ZWO's ASI SDK. It streams 16-bit video binned 2×2
  (1920×1080 mono on the ASI585MC), stretched to 8 bit, over PushNav's
  existing camera protocol. It also has `--list` and `--selftest`
  diagnostics.
- **Field of view from the optics**: frame size and FOV come from the
  camera and the configured focal length, not the fixed 8.86° and
  1280×720 of the stock camera.
- **Narrow-field star database** (3.7°–5.4°, Gaia to magnitude 9.5). It's
  built at setup, and the solver picks whichever database covers the
  camera's field.
- **Star detection tuned for small, sharp stars** (1 px matched filter, 4σ).
  On real ASI585MC + FMA135 stacks degraded to single-exposure noise, every
  frame from 0.1 s exposures up solved, while the stock settings failed on
  0.25–0.5 s frames in two of three test fields.
- **Mac setup, launch and configuration scripts**, plus tests with a
  simulated ZWO camera (`tests/test_zwo.py`).

### Known issues

- Live-view markers and labels look about a third smaller than with the
  stock camera, because the frames are larger. This is cosmetic only.
- PushNav runs from source; there's no double-click `.app` build yet.

---

## Licences and credits

- **PushNav** © Arun Venkataswamy, and these modifications, are licensed
  under the **GNU GPL v3** ([`LICENSE`](LICENSE)).
- **ZWO ASI SDK** v1.41 (redistributed from the INDI project's copy) is under
  ZWO's licence, [`camera/zwo/sdk/license.txt`](camera/zwo/sdk/license.txt).
  It's a closed-source binary library.
- **libusb** 1.0.30 is under the GNU LGPL 2.1
  ([`camera/zwo/sdk/lib/mac_arm64/COPYING.libusb`](camera/zwo/sdk/lib/mac_arm64/COPYING.libusb)).
  It's unmodified; the source is at
  <https://github.com/libusb/libusb/tree/v1.0.30>.
- Star data: ESA Gaia DR3 via tetra3rs. For other data credits, see
  [`README-pushnav.md`](README-pushnav.md#third-party-data).

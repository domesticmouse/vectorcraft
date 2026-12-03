# macOS DMG window

## Overview

What Finder shows when the DMG opens: a 660 × 400 pt background with the app icon and the
`Applications` link side by side. `package.sh` copies these files into the image; nothing here is
generated at build time, so the DMG builds with a plain `hdiutil create -srcfolder` (no Finder
scripting on CI, nothing extra installed in the signing job).

| File | What |
|---|---|
| `background.svg` | Source of the background: the app icon (`assets/app-icon/vectorcraft-small.svg`, linked, not copied) cropped as a cover on the VectorCraft colour field (`#e8573f`), Ink and Paper, Inter and JetBrains Mono (from `assets/fonts`, not embedded). |
| `background.tiff` | The background at 1x (660 × 400 px, 72 dpi) and 2x (1320 × 800 px, 144 dpi) in one HiDPI TIFF (Deflate, sRGB). Goes to `.background/background.tiff`. |
| `DS_Store` | Finder's view settings for the volume: window size, icon size 128, VectorCraft.app at (326, 205), `Applications` at (574, 205), and the background. Goes to `.DS_Store`. |
| `generate.py` | Writes `background.tiff` and `DS_Store` from the SVG and the layout above. |

## Rules

- **The volume name has no version** (`VectorCraft`, not `VectorCraft <version>`). `.DS_Store` points at the
  background through an alias that includes the volume name, so a versioned name loses the
  background. The DMG file name still carries the version.
- **Finder draws the icon labels in black in light and dark mode** when a window has a background,
  so the area under both icons stays light (Paper).
- **Nothing goes inside the icon boxes:** artwork keeps 10 pt clear of each 128 pt icon box and of
  the label strip under it.

## Regenerate

Edit `background.svg` (or the layout constants in `generate.py`), then run, on any OS:

```sh
pip install 'pillow>=12' ds_store==1.3.3 mac_alias==2.2.3
python3 packaging/macos/dmg/generate.py   # needs resvg on PATH, as packaging/icons.sh
```

It renders the SVG with resvg using only the fonts in `assets/fonts`, so the pixels are the same
on every machine, and writes `DS_Store` from scratch: the background alias holds the volume name
and `/.background/background.tiff`, nothing from the machine that ran it. The window is 660 × 432
with Finder's 32 pt title bar; the content area is 660 × 400.

## Interface
- [generate.py:HERE] Path constant for the script directory.
- [generate.py:FONTS] Path constant pointing to ../../../assets/fonts relative to HERE.
- [generate.py:VOLUME] Volume name constant ("VectorCraft").
- [generate.py:WIDTH] Window content width constant (660 pt).
- [generate.py:HEIGHT] Window content height constant (400 pt).
- [generate.py:TITLE_BAR] Window title bar height constant (32 pt).
- [generate.py:ICON_SIZE] DMG icon size constant (128).
- [generate.py:ICONS] Icon position mapping for "VectorCraft.app" and "Applications".
- [generate.py:FIXED_DATE] Fixed UTC datetime constant (2026-10-08) used for deterministic ICC and alias metadata.
- [generate.py:render] Function render(svg, width, out) invoking resvg and returning an RGB PIL Image.
- [generate.py:srgb_profile] Function srgb_profile() returning deterministic sRGB ICC profile bytes.
- [generate.py:write_tiff] Function write_tiff(svg, out) writing a 1x/2x multi-page Deflate-compressed RGB TIFF with an sRGB ICC profile.
- [generate.py:background_alias] Function background_alias() returning serialized macOS Finder alias bytes for /.background/background.tiff.
- [generate.py:write_ds_store] Function write_ds_store(out) writing Finder window bounds, icon view options, and icon positions to a DS_Store file.
- [generate.py:main] Script entry point (__main__) generating background.tiff and DS_Store from background.svg.
- packaging/macos/dmg/background.svg (source background artwork linking assets/app-icon/vectorcraft-small.svg and using Inter/JetBrains Mono from assets/fonts)
- packaging/macos/dmg/background.tiff (HiDPI TIFF placed at .background/background.tiff)
- packaging/macos/dmg/DS_Store (Finder volume view settings placed at .DS_Store)
- packaging/macos/dmg/generate.py (CLI generator script invoked via python3 packaging/macos/dmg/generate.py)
- DMG volume layout: volume name VectorCraft with entries VectorCraft.app, Applications, .background/background.tiff, and .DS_Store.
- Referenced build/regeneration tools and packages: package.sh, hdiutil create -srcfolder, resvg, packaging/icons.sh, pillow>=12, ds_store==1.3.3, mac_alias==2.2.3.

## Invariants
- [generate.py:main] Requires resvg on PATH via shutil.which("resvg"), exiting via sys.exit if missing.
- [generate.py:render] Invokes resvg with --skip-system-fonts, --use-fonts-dir FONTS, and check=True so rendering depends only on repo fonts in assets/fonts (deterministic across machines and OSes) and fails on non-zero exit.
- [generate.py:srgb_profile] Overwrites ICC creation date bytes icc[24:36] with FIXED_DATE and exits via sys.exit if profile ID bytes icc[84:100] are non-zero.
- [generate.py:write_tiff] Writes a 2-page Deflate-compressed sRGB TIFF with 1x (660 x 400 px, 72 dpi) and 2x (1320 x 800 px, 144 dpi) images, verifying page 1 reports dpi (144, 144) and exiting via sys.exit otherwise.
- [generate.py:background_alias] Uses fixed VolumeInfo and TargetInfo parameters (VOLUME, FIXED_DATE, H+ filesystem, ejectable disk type 5, CNIDs 25/26) for /.background/background.tiff, excluding machine-specific metadata.
- Nothing in packaging/macos/dmg/ is generated at DMG build time; package.sh copies pre-generated files and builds with plain hdiutil create -srcfolder without Finder scripting on CI or extra tools in the signing job.
- Window dimensions are 660 x 432 pt (32 pt Finder title bar plus 660 x 400 pt content area).
- background.svg links assets/app-icon/vectorcraft-small.svg (not copied) and uses Inter and JetBrains Mono from assets/fonts (not embedded) with VectorCraft colour field (#e8573f), Ink, and Paper.
- DS_Store is created from scratch with icon size 128, VectorCraft.app position (326, 205), Applications position (574, 205), window size, and the background image alias reference.
- The DMG volume name has no version ('VectorCraft', not 'VectorCraft <version>') because the .DS_Store background alias encodes the volume name; the DMG file name carries the version instead.
- The area under both icons stays light (Paper) because Finder draws icon labels in black in both light and dark mode when a window has a background; artwork maintains 10 pt clearance from each 128 pt icon box and its label strip so nothing is drawn inside the icon boxes.

## Side Effects
- [generate.py:render] Spawns external resvg subprocess reading svg and FONTS, writes PNG output to out, and opens out with PIL.Image.
- [generate.py:write_tiff] Creates a temporary directory via tempfile.TemporaryDirectory, writes multi-page TIFF file out, and re-opens out to verify DPI metadata.
- [generate.py:write_ds_store] Removes an existing file at out via os.remove and writes a new DS_Store file via DSStore.open.
- [generate.py:main] Probes PATH for resvg via shutil.which and writes/overwrites background.tiff and DS_Store in HERE from background.svg.
- Running pip install 'pillow>=12' ds_store==1.3.3 mac_alias==2.2.3 installs Python package dependencies into the local environment.
- Running package.sh copies background.tiff to .background/background.tiff and DS_Store to .DS_Store in the source folder and runs hdiutil create -srcfolder to build the DMG file.

## Verification
- Run: `python3 -m py_compile packaging/macos/dmg/generate.py`

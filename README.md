<p align="center"><img src="usr/share/icons/hicolor/scalable/apps/io.github.xlcheese.XlCalculator.svg" alt="" width="128"></p>
<h1 align="center">xl-Calculator</h1>
A calculator for Linux Mint and the Cinnamon desktop, made in the style of the
Mint X-Apps: the system theme, and nothing that looks out of place next to Xed
or Xviewer. Its menus are a [Buffet menu](https://github.com/xlcheese/buffet-menu):
every menu at once, from one button in the title bar.

![Scientific mode](screenshots/scientific.png)

## Modes

Click the title, which shows the mode in use, to choose another mode (or press
Alt+M, or Ctrl+Alt and the mode's first letter).

- **Basic**: everyday sums
- **Scientific**: powers, roots, trigonometry, logarithms, factorials, combinations, and a menu of more functions
- **Financial**: loans and savings (N, I/Y, PV, PMT, FV), cash flows (NPV, IRR), and depreciation
- **Programmer**: HEX, DEC, OCT, and BIN; word sizes from 8 to 64 bits; and bitwise operators
- **Unit Converter**: twelve categories, converted as you type
- **Currency Converter**: about 150 currencies, with official rates from the European Central Bank, the United Nations Treasury, and the Bank of Canada (and a daily copy of them in [xlrates](https://github.com/xlcheese/xlrates), for networks that block one of those sites)

Every answer goes into a history you can click to reuse. The history can be
printed like an adding-machine tape. With `python3-mpmath` installed, answers
can have up to 50 decimal places.

Press **F1** in the app for the documentation, and **Ctrl+F1** for the keyboard
shortcuts.

## The Buffet menu

The button at the left of the title bar (or **F10**) shows every menu at once,
side by side, with the keyboard shortcuts next to the items. **Alt** and a menu's
underlined letter opens it at that menu: Alt+V for View. The modes are in the
title instead, one click away, and the title bar's close button (or Ctrl+W, and
Ctrl+Q for every window) closes the window. **Edit → Preferences → Menu** moves
the button to the right if you prefer, sets how the Buffet menu lays out its
menus, or switches back to a classic menu bar, with Mode, Close and Quit in its
menus.

On a Wayland desktop, xl-Calculator runs through XWayland, so that the Buffet menu
can place itself. **Wayland pop-ups (experimental)**, in the same place, opens it
as Wayland pop-ups attached to the window instead, with xl-Calculator running on
Wayland itself, from the next time it starts.

![The Buffet menu](screenshots/buffet-menu.png)

| Basic | Financial | Programmer |
|---|---|---|
| ![Basic](screenshots/basic.png) | ![Financial](screenshots/financial.png) | ![Programmer](screenshots/programmer.png) |

| Unit Converter | Currency Converter |
|---|---|
| ![Unit Converter](screenshots/unit-converter.png) | ![Currency Converter](screenshots/currency-converter.png) |

## Install

### Linux Mint and Ubuntu (PPA)

Add the xl-apps PPA once, and xl-Calculator updates with the rest of the system:

```
sudo add-apt-repository ppa:xl-cheese/xl-apps
sudo apt update
sudo apt install xl-calculator
```

It's built for Ubuntu 24.04 (Linux Mint 22) and Ubuntu 26.04 (Linux Mint 27). The
same PPA has the other xl apps.

### Linux Mint, Ubuntu, and Debian (.deb)

Or download the `.deb` from the [latest release](https://github.com/xlcheese/xlcalculator/releases/latest)
and open it, or install it from a terminal:

```
sudo apt install ./xl-calculator_0.14.1_all.deb
```

It doesn't update by itself: install the next release's `.deb` the same way.

Either way, xl-Calculator then appears in the menu under **Accessories**.

Until version 0.10, xl-Calculator was called Xcalculator. Installing xl-Calculator
replaces it, and the first time it starts it copies over your settings, history,
and downloaded exchange rates.

### Other distributions (Flatpak)

On Fedora, KDE Plasma, Deepin, and any other distribution with Flatpak, download
the `.flatpak` from the [latest release](https://github.com/xlcheese/xlcalculator/releases/latest)
and open it, or install it from a terminal:

```
flatpak install --user xl-calculator-0.14.1.flatpak
```

If the GNOME runtime it needs isn't installed yet, Flatpak offers to download it
from Flathub. The Flatpak updates only when you install a newer release's file.
It can't refresh the exchange rates while xl-Calculator is closed, so that
setting is greyed out in Preferences; **Refresh Rates** and the automatic refresh
work as usual.

To run it without installing, you need Python 3 and GTK 3 (both come with Linux
Mint):

```
sudo apt install python3-gi python3-gi-cairo gir1.2-gtk-3.0 python3-mpmath iso-codes
python3 usr/lib/xl-calculator/xl_calculator.py
```

`python3-gi-cairo` is needed for printing, and `python3-mpmath` for more than
15 decimal places. xl-Calculator still runs without them.

## The code

The program is in `usr/lib/xl-calculator/`, one file for each part:

| File | What it holds |
|---|---|
| `xl_calculator.py` | starts the program (one `Gtk.Application`, any number of windows) |
| `window.py` | the calculator window: menus, display, keypad layouts, keyboard, and clipboard |
| `basic.py` | typing a calculation and working it out, shared by Basic, Scientific, and Financial |
| `scientific.py` | Scientific's functions, the 2nd key, angle units, and the f(x) menu |
| `financial.py` | loans and savings, cash flows, amortization, and depreciation |
| `programmer.py` | bases, word sizes, and bitwise operators |
| `converter.py` | the Unit Converter and its exact conversion factors |
| `currency.py` | the Currency Converter: downloading, keeping, and refreshing the exchange rates |
| `engine.py` | the arithmetic behind every mode, and how answers are written |
| `history.py` | the history above the display, and the saved history file |
| `menus.py` | the Buffet menu and its header bar, made from the menu bar's items, or the menu bar |
| `buffet.py` | the Buffet menu itself, copied from [Buffet Menu](https://github.com/xlcheese/buffet-menu) |
| `printing.py` | printing the history as a calculator tape, and Print Preview |
| `preferences.py` | the Preferences window, and the settings it changes |
| `documentation.py` | the Documentation pages and the keyboard shortcuts |
| `config.py` | where settings are kept, and facts about the program |
| `i18n.py` | translations |
| `easter_egg.py` | try 5318008 = |

Each mode's keys live in a small class in its own file (`BasicMode`,
`ProgrammerMode` and so on); the window combines them.

## Build the package

```
sudo apt install debhelper gettext
dpkg-buildpackage -us -uc -b
```

The package is written to the folder above this one. `debian/rules` uses the
Makefile, which can also be used on its own:

- `make` compiles the translations and writes the menu entry
- `make install` installs everything under `/usr` (or `PREFIX`, into `DESTDIR`)
- `make pot` updates `po/xl-calculator.pot` after any text in the program changes

The Flatpak is built from `flatpak/io.github.xlcheese.XlCalculator.yml` (`flatpak/TESTING.md` has
the checklist for trying it on other desktops):

```
flatpak-builder --user --install --force-clean build-dir flatpak/io.github.xlcheese.XlCalculator.yml
```

## Translate

xl-Calculator uses gettext. The Swedish translation is by Daniel Nylander.
Spanish, French, German, Brazilian Portuguese, and Russian are included as
drafts that still need a review by native speakers: corrections are very
welcome.

To start a new language, for example Italian:

```
msginit -i po/xl-calculator.pot -l it -o po/it.po
```

Translate the `msgstr` lines in `po/it.po` (with Poedit, or any text editor),
add `it` to `po/LINGUAS`, and run `make`. To try it from the source folder:

```
make
LANGUAGE=it python3 usr/lib/xl-calculator/xl_calculator.py
```

Currency names come already translated from the `iso-codes` package.

Calculator notation stays as it is: sin, HEX, NPV, MR, and the like are the same
in every language. Text in braces, such as `{mode}`, and markup such as
`<b>…</b>` must be kept exactly.

## License

Copyright © 2026 Wesley Hayslip

xl-Calculator is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version. See [LICENSE](LICENSE).

Developed with the help of Claude, an AI assistant by Anthropic.

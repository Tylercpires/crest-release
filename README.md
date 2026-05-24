# Crest

A Windows desktop stock watchlist dashboard. Organize tickers across any number of named lists and open Yahoo Finance charts or news for your selections in a single click.

> **This is a beta release.** Crest is under active development. Features, behavior, and data formats may change between versions. Use at your own discretion.

---

## System Requirements

- Windows 10 or later (64-bit)
- An internet connection is required to search for tickers and open charts.

---

## Installation

Run the provided installer and follow the on-screen prompts. No additional configuration is required. Crest can be uninstalled from Windows Settings like any other application.

**Windows SmartScreen warning:** Because Crest is not yet code-signed, Windows may display a SmartScreen prompt when you run the installer. If this appears, click **More info** and then **Run anyway** to proceed with the installation.

---

## Features

### List Management

- **Create:** Add as many named lists as you need to organize your tickers.
- **Rename:** Click any list title to rename it inline.
- **Delete:** Remove a list and all its tickers via a confirmation dialog.
- **Drag-To-Reorder:** Grab any list header and drag it left or right to reorder columns.

### Ticker Management

- **Quick-add:** Type one or more comma or space-separated ticker symbols in the input field and press Enter or **Add**.
- **Search:** Search for tickers by symbol or company name using the search button.
- **Remove Selected:** Delete all currently selected tickers in a list.
- **Clear List:** Remove all tickers from a list at once.

### Context Menu

Right-click any ticker to open a context menu with two options:

- **Open Chart:** Opens the Yahoo Finance advanced chart for that ticker.
- **Open News:** Opens the Yahoo Finance news page for that ticker.

### Selection

| Action | Effect |
|---|---|
| Click | Select (click again to deselect) |
| Ctrl+Click | Toggle individual ticker |
| Shift+Click | Select a contiguous range |
| Ctrl+A | Select all tickers in the focused panel |
| Escape | Clear selection |
| Delete / Backspace | Remove selected (with confirmation) |
| Double-click | Open the Yahoo Finance chart for that ticker |

Selections are automatically cleared when focus moves to a different panel.

### Chart & News Launch

- **Open Charts:** Opens the advanced Yahoo Finance chart for every ticker in a list with a single click.
- **Open News:** Opens the Yahoo Finance news page for every ticker in a list with a single click.

---

## Data Storage

Your watchlist data is saved to `data.json` in the same folder as the application. The file is written automatically after every change and can be backed up or moved freely.

No data is transmitted to any third party. Ticker searches and chart links use Yahoo Finance's public APIs and your default browser.

---

## Beta Notice

Crest is currently in beta. As a beta user, you may encounter bugs or incomplete features. Beta builds may stop working when a new version is released. Your feedback during this period is appreciated and helps shape the final release.

---

© 2026 T. Pires. All rights reserved.

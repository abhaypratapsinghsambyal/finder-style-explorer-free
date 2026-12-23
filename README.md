# Finder-style Explorer for Windows · Free

> Bring a macOS Finder-inspired file browsing experience to Windows 11.

**By Abhay** · Version 1.3.0 · C++ · Windhawk · x64 Windows 11

## Free edition

- Always uses **light mode** even if Windows is set to dark mode.
- Finder-inspired sidebar, glass styling, icons, list, path columns and gallery.
- Three window layouts: centered, compact and open-dialog.
- Inline rename: select one file/folder and press **F2**, or right-click → **Rename**. Edit the filename, press **Enter** to confirm, or **Esc** to cancel. Clicking elsewhere cancels.
- Use the native Explorer option when you need the original Windows interface.

**Paid version coming soon:** a separate full edition with dark mode, planned as a $1 one-time purchase. This repository contains only the free source; dark-mode controls and palette are not included.

## Installation

1. Install Windhawk from its official website: https://windhawk.net/
2. Open Windhawk → Create a new mod. Replace the sample source with [finder-style-explorer-free.wh.cpp](finder-style-explorer-free.wh.cpp).
3. Compile and enable it. Disable overlapping Explorer mods and never enable both editions together.
4. Open a fresh File Explorer window. Test with a disposable file, not important documents.
5. If needed, disable the mod in Windhawk to restore ordinary Explorer.

## Compatibility & status

Independent community development preview, not yet in the official Windhawk catalog. Windows 11 x64 only; Windows dark appearance is ignored by the custom Finder surface. Native Explorer/high-contrast fallback follows your system accessibility settings. The Open dialog layout is an Explorer layout, not a replacement for other apps' file pickers.

The source was compiled with the Windhawk C++ toolchain. Disposable tests cover filename validation, duplicate destination protection, and Windows Shell file/folder renames. Live Explorer UI and physical touchpad behavior require more testing on different machines.

Unofficial project. Not affiliated with Apple or Windhawk. This repository is a clean free-edition repository; the private full version is not published.

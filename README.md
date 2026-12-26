<img width="1024" height="1024" alt="icon" src="https://github.com/user-attachments/assets/c0e20f5a-4407-489c-a25c-7a2c2685451e" />


# Fasty

A minimal DuckDuckGo-based browser for Windows, built on Electron with a Windows 11 style interface.

## Features

- First-run setup: light, dark or automatic theme, tabs on or off, language
- Simple tab bar and address bar, one renderer process per tab
- Pinned and most visited sites on the start page
- Unpacked extension loading (limited API support)
- Search suggestions on the start page
- Choice of search engine: DuckDuckGo, Google, Bing, Brave, Startpage, Ecosia, Yandex
- Custom start page with your own background image
- Hides promotions and AI prompts on search result pages
- English and Turkish

## Shortcuts

Ctrl+T, Ctrl+W, Ctrl+Tab, Ctrl+L, Ctrl+R / F5, Alt+Left / Right, Ctrl +/-/0

## Requirements

64-bit Windows 10 or 11.

## Building (Linux)

1. Download `electron-v45.8.2-win32-x64.zip` from the Electron releases and extract it to `win/`.
2. Rename `win/electron.exe` to `Fasty.exe`. Delete `default_app.asar`, `dxcompiler.dll`, `dxil.dll`, `vulkan-1.dll` and `vk_swiftshader*`.
3. Run `makensis fasty.nsi`.

## Known limitations

- No automatic updates.
- No history, bookmarks or extension support.
- The installer is unsigned, so SmartScreen may warn you.

# DEREVO Translate release history

[English home](README.en.md)　·　[Setup](TESTING.en.md)　·　[Русский](CHANGELOG.md)

## 0.10.1 Standard · Windows x64

- One installer for Russian and English. Setup suggests a language using Windows display settings.
- Change the interface language independently in the desktop app and the browser popup. Each remembers your choice.
- Both translation models and the shared library are unchanged. [Setup guide](TESTING.en.md).

## 0.10.0 Standard · Windows x64

- Choose an English or Russian installer. The English edition includes English desktop controls, help, diagnostics, feedback and browser controls.
- Both editions use the same local OPUS-MT INT8 models and 5,048 library entries. Translation runs on the CPU.
- The extension supports pages and drafts. Connect it manually from **? → Browser**.
- Save feedback locally and share it manually. [See the guide](TESTING.en.md).

## 0.9.0 · Test release

- Expanded the shared library to 5,048 entries and added a conversational English-to-Russian model.
- Short messages can use up to three earlier visible messages in the same conversation.
- Press Ctrl + Alt + T again to read a new selection. Esc closes the preview.
- The extension limits retries when a site keeps restoring the original text. You can still translate manually.
- Live translation has a separate language direction for the selected area.

### What to check

Compare two adjacent messages. Check names, numbers and negatives, then change the selection and confirm the preview updates.

### Limitations

OCR may miss small or slanted labels. Some editors do not expose selected text to Windows. Try the pencil or capture a screen area with Ctrl + Alt + S.

[0.9.0 guide and checksum](https://github.com/DEREVO-STUDIO/DEREVO-Translate-Releases/releases/tag/v0.9.0)

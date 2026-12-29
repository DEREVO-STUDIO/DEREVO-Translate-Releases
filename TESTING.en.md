# Setup and troubleshooting

[English home](README.en.md)　·　[Feedback](FEEDBACK.en.md)　·　[Русский](TESTING.md)

## Install on Windows

[Download the English installer · 249 MB](https://github.com/DEREVO-STUDIO/DEREVO-Translate-Releases/releases/download/v0.10.0/DEREVO-Translate-0.10.0-Standard-EN-Setup-x64.exe). It includes the app, both OPUS-MT INT8 models and the English browser extension. You only need the EXE.

- Use Windows 10 version 2004 or later, or Windows 11, on x64. Allow about 1 GB of free space.
- Save drafts and quit DEREVO Translate from the system tray before installing. The English edition uses the same folder and browser connection as the Russian edition. Choose one edition. Avoid installing over a newer version.
- Run the installer. Missing Visual C++ x64 or Windows text recognition components may require an internet connection to Microsoft, administrator approval or a restart.
- Open **DEREVO Translate** from Start. **Standard** runs on your CPU. **Auto** detects the source language. The Advanced model is outside this package.

### Verify the download

This installer has no publisher signature. Keep Windows protection enabled. Open PowerShell in your download folder and run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\DEREVO-Translate-0.10.0-Standard-EN-Setup-x64.exe'
```

Compare the result with [SHA256SUMS-EN.txt](https://github.com/DEREVO-STUDIO/DEREVO-Translate-Releases/releases/download/v0.10.0/SHA256SUMS-EN.txt). If it differs, do not run the file.

```text
9dcc1611686768e7388c61de9e68b29dc0c4427a1521c7ac2b3beea5ed074206
```

## Try the shortcuts

| Action | How to test |
| --- | --- |
| Translate text | Paste “Спасибо за помощь!” and look for “Thanks for your help!” |
| Preview a selection | Select text in another app and press Ctrl + Alt + T. Press Esc to close |
| Read an image | Press Ctrl + Alt + S and drag around a clear line of text |
| Translate a live area | Press Ctrl + Alt + L, select an area in one window and press the shortcut again to stop |
| Show or hide the app | Press Ctrl + Alt + D |

Check names, numbers, technical terms and negatives before using a translation.

## Connect your browser

The extension was tested in Opera GX. Other Chromium browsers may behave differently. The extension can read regular HTTP and HTTPS pages and communicates with the translator on your PC. Use it only where you have permission to process page content.

1. Open **? → Browser** in the desktop app. Choose a browser and click **Open browser**. If the tab is blank, use **Copy address** and paste the address into your browser.
2. On the extensions page, enable **Developer mode** and click **Load unpacked**.
3. Click **Copy path** in the desktop app. Paste it into the folder picker and select the **extension** folder. The default path is `%LOCALAPPDATA%\Programs\DEREVO Translate\extension`.
4. In the extension menu, click **Check connection and give feedback**. Wait for **Connected**. Save drafts and reload your tabs.
5. On a regular web page, click **EN** to translate Russian into English. Click **EN** again to restore the page. Try the pencil in an empty draft without a recipient.

![Page translation and new messages in a demo chat](media/chat-010-en.gif)

Gmail, Telegram Web and LinkedIn can show a reply card automatically. If saving is enabled, edited lines may be stored locally. Clear the checkbox before replacing a draft to skip saving. To disable the extension, switch it off on the browser’s extensions page.

## If something goes wrong

| Symptom | What to try |
| --- | --- |
| Shortcut does nothing | Open **? → Diagnostics**. Check whether another app uses the same shortcut |
| Image translation fails | Check Russian and English OCR in **Diagnostics** and confirm Windows Update is available |
| Visual C++ setup fails | Install [Microsoft Visual C++ x64](https://aka.ms/vc14/vc_redist.x64.exe) and rerun Setup |
| Browser cannot connect | Check that both components are 0.10.0 on the same PC. Check the extension folder and rerun Setup if registration is missing |
| Toolbar is missing | Reload a regular web page. Browser settings and other internal pages restrict extensions |
| OCR misses text | Zoom in and select a single line. If you can highlight the text, use Ctrl + Alt + T instead |

[Report a problem](FEEDBACK.en.md)

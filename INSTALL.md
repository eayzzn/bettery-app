# Install Bettery

macOS blocks Bettery the first time you open it. This page shows you how to open it anyway. You only do this once.

**Why does macOS block it?** Bettery does not have a paid Apple certificate, so Apple has not checked the app. macOS says so and leaves the decision to you. Go on only if you trust Bettery and downloaded it from this page.

You need macOS 26 or later and the password you log in to your Mac with. Your account has to be an administrator.

## 1. Download Bettery

Open the [latest release](https://github.com/eayzzn/bettery-app/releases/latest). Under **Assets**, click the file that ends in `.dmg`. You do not need the two source code files.

<img src="images/install/1-download.png" width="720" alt="The Assets list of a release on GitHub. The file Bettery-1.2.dmg at the top is marked.">

## 2. Drag it into Applications

Open the file in your Downloads folder. A window appears. Drag Bettery onto the Applications folder in it.

<img src="images/install/2-applications.png" width="520" alt="The Bettery window: on the left the Bettery icon, on the right the Applications folder, with an arrow between them.">

## 3. Open Bettery and click Done

Close that window. In Finder, open **Applications** and double-click Bettery. macOS blocks it and shows this message. Click **Done**, not Move to Trash.

<img src="images/install/3-blocked.png" width="297" alt="Message from macOS: “Bettery” Not Opened. Apple could not verify “Bettery” is free of malware that may harm your Mac or compromise your privacy. Buttons: Move to Trash and Done. Done is marked.">

Do not skip this step. The button you need next only appears after macOS has blocked Bettery.

## 4. Click Open Anyway

Open the Apple menu at the top left → **System Settings** and click **Privacy & Security** in the sidebar. Scroll all the way down to **Security**. Next to “Bettery” was blocked to protect your Mac, click **Open Anyway**.

<img src="images/install/4-open-anyway.png" width="488" alt="The Security section in System Settings: “Bettery” was blocked to protect your Mac. The Open Anyway button next to it is marked.">

## 5. Confirm

macOS asks one more time. Click **Open Anyway**, not the blue Move to Trash button. Then confirm with your password or Touch ID.

<img src="images/install/5-confirm.png" width="297" alt="Message from macOS: Open “Bettery”? Buttons: Move to Trash, Open Anyway and Done. Open Anyway is marked.">

That's it. Bettery opens a short setup and then sits in your menu bar, at the top right of the screen. It has no icon in the Dock. From now on it opens like any other app.

## If something looks different

**There is no Open Anyway button.** It disappears about an hour after macOS blocked the app. Open Bettery again, click Done and go back to Privacy & Security.

**You use a Mac from work or school.** The people who manage it may have turned this off. Ask them.

**macOS says Bettery is damaged.** Then the file is not intact. Move it to the Trash and download it again from the [latest release](https://github.com/eayzzn/bettery-app/releases/latest). If the message comes back, please open an [issue](https://github.com/eayzzn/bettery-app/issues).

**You clicked Move to Trash.** No harm done. Start again at step 2.

**You know the trick with right-click → Open.** It no longer works. Apple removed it in macOS 15.

## Check your download (optional)

GitHub shows a checksum next to the `.dmg` file. Copy it with the button beside it. Then open Terminal and enter this:

```sh
shasum -a 256 ~/Downloads/Bettery-*.dmg
```

If the result matches everything after `sha256:`, your file is exactly the one on GitHub.

## Other apps

These steps work for other apps that macOS blocks with the same message. Do it only for apps you trust, and download them from the developer's own page.

---

The pictures show macOS 27 in dark mode. The two messages in steps 3 and 5 are redrawn with the wording macOS uses.

[Back to Bettery](README.md)

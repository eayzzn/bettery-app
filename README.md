# Bettery

Your battery, in your Mac's menu bar. Free, no account, no App Store.

**[Download the latest version](https://github.com/eayzzn/bettery-app/releases/latest)** · macOS 26 or later · [Website](https://www.eayzzn.com/bettery/)

<p>
  <img src="images/popup.png" width="280" alt="The Bettery popup: 64%, charging, full in 0:19 h. Below it the energy mode and six tiles with charging power, power draw, health, cycles, temperature and charge limit.">
  &nbsp;&nbsp;
  <img src="images/history.png" width="560" alt="The history: used 47% in 4:07 hours, most of it from 11:20 to 12:25, when Xcode used a great deal. Below it a chart of the charge.">
</p>

## What it does

- Shows your charge in the menu bar icon: green is charging, yellow is saving power, red is 20% or less
- Time left, power draw, health, cycles and temperature in the popup
- Shows which apps use a lot of power, and quits them if you like
- Keeps a history that tells you what drained the battery
- Sets the charge limit (macOS 26.4 or later) and switches the energy mode

## Install

**[Step-by-step guide with pictures](INSTALL.md)**

1. Download the `.dmg` file from the [latest release](https://github.com/eayzzn/bettery-app/releases/latest) and open it.
2. Drag Bettery into the Applications folder.
3. Open Bettery. **macOS blocks it the first time.** Click Done, not Move to Trash.
4. Open System Settings → Privacy & Security, scroll down and click **Open Anyway** next to Bettery. Click **Open Anyway** again, not Move to Trash, and confirm with your password.

You only do this once. macOS blocks the first start because Bettery does not have a paid Apple certificate, so Apple has not checked the app. If you would rather not run apps like that, that is a good reason not to install it.

After that, Bettery finds updates on its own if you allow it. Every update is signed, and Bettery checks the signature before it installs anything.

## Privacy

Everything Bettery measures stays on your Mac. The only thing it loads from the internet are updates. Feedback leaves your Mac only when you send it yourself. The [privacy policy](https://www.eayzzn.com/datenschutz.html) (in German) says what happens to it.

## Uninstall

First put back what Bettery changed in macOS. Open Bettery's settings:

- **General:** turn off Open at Login.
- **Menu Bar:** turn off Hide Apple’s Battery Icon if you want Apple's icon back.
- **Charging:** set the charge limit you want to keep. macOS keeps the last one, and the last energy mode too. You can change both later in System Settings → Battery.

Then quit Bettery and move it to the Trash.

To delete your settings and your history as well, open Finder, choose Go → Go to Folder and move these to the Trash. Some may not be there.

- `~/Library/Application Support/Bettery`
- `~/Library/Preferences/ey.Bettery.plist`
- `~/Library/Caches/ey.Bettery`
- `~/Library/HTTPStorages/ey.Bettery`
- `~/Library/Logs/Bettery`

If you allowed Bettery to switch the energy mode without a password, remove that permission in Terminal:

```sh
sudo rm /etc/sudoers.d/bettery
```

## Questions and bugs

Open Bettery's settings and choose **Feedback**. Pick what it is about: a bug, an idea or something else. Describe it and click **Send**. The report goes straight to me and is not public. It includes details about your Mac and, if its switch is on, the app log. You can look at the whole report first. If you want a reply, include a contact in the description. You can also save the report as a file.

You can also open an [issue](https://github.com/eayzzn/bettery-app/issues) by hand. Issues are public. Tell me your macOS version, your Mac and what happened.

---

© 2026 eayzzn. Bettery is free to use. The source code is not public. Bettery contains [Sparkle](https://sparkle-project.org) ([licence](licenses/Sparkle.txt)).

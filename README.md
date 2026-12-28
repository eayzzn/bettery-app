# Bettery

Your battery, in your Mac's menu bar. Free, no account, no App Store.

**[Download the latest version](https://github.com/eayzzn/bettery-app/releases/latest)** · macOS 26 or later · [Website](https://www.eayzzn.com/bettery/) · [Deutsch](#deutsch)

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

1. Download the `.dmg` file from the [latest release](https://github.com/eayzzn/bettery-app/releases/latest) and open it.
2. Drag Bettery into the Applications folder.
3. Open Bettery. **macOS blocks it the first time.** Close the message, do not move the app to the Trash.
4. Open System Settings → Privacy & Security, scroll down and click **Open Anyway** next to Bettery. Confirm with your password.

You only do this once. macOS blocks the first start because Bettery does not have a paid Apple certificate, so Apple has not checked the app. If you would rather not run apps like that, that is a good reason not to install it.

After that, Bettery finds updates on its own if you allow it. Every update is signed, and Bettery checks the signature before it installs anything.

## Privacy

Everything Bettery measures stays on your Mac. The only thing it loads from the internet are updates.

## Uninstall

Quit Bettery and move it to the Trash. To remove the rest, delete the folder `~/Library/Application Support/Bettery`. If you allowed Bettery to switch the energy mode without a password, remove that permission in Terminal:

```sh
sudo rm /etc/sudoers.d/bettery
```

## Questions and bugs

Please open an [issue](https://github.com/eayzzn/bettery-app/issues). Tell me your macOS version, your Mac and what happened.

---

## Deutsch

Dein Akku in der Menüleiste deines Macs. Kostenlos, ohne Konto, ohne App Store.

**[Neueste Version laden](https://github.com/eayzzn/bettery-app/releases/latest)** · ab macOS 26 · [Webseite](https://www.eayzzn.com/bettery/)

### Das kann Bettery

- Zeigt den Ladestand im Symbol der Menüleiste: Grün lädt, Gelb spart Strom, Rot heißt 20 % oder weniger
- Restzeit, Verbrauch, Zustand, Ladezyklen und Temperatur im Popup
- Zeigt, welche Apps viel Strom verbrauchen, und beendet sie auf Wunsch
- Führt ein Protokoll, das dir sagt, was den Akku geleert hat
- Stellt das Ladelimit ein (ab macOS 26.4) und wechselt den Energiemodus

### Installieren

1. Lade die `.dmg`-Datei der [neuesten Version](https://github.com/eayzzn/bettery-app/releases/latest) und öffne sie.
2. Zieh Bettery in den Ordner Programme.
3. Öffne Bettery. **macOS blockiert den ersten Start.** Schließ die Meldung und leg die App nicht in den Papierkorb.
4. Öffne Systemeinstellungen → Datenschutz & Sicherheit, scrolle nach unten und klick bei Bettery auf **Dennoch öffnen**. Bestätige mit deinem Passwort.

Das ist nur einmal nötig. macOS blockiert den ersten Start, weil Bettery kein bezahltes Apple-Zertifikat hat. Apple hat die App also nicht geprüft. Wenn du solche Apps lieber nicht nutzt, ist das ein guter Grund, sie nicht zu installieren.

Danach findet Bettery Updates von selbst, wenn du es erlaubst. Jedes Update ist signiert, und Bettery prüft die Signatur vor dem Installieren.

### Datenschutz

Alles, was Bettery misst, bleibt auf deinem Mac. Aus dem Internet lädt Bettery nur Updates.

### Entfernen

Beende Bettery und leg es in den Papierkorb. Für den Rest lösch den Ordner `~/Library/Application Support/Bettery`. Hast du den Energiemodus ohne Passwort erlaubt, entfern die Erlaubnis im Terminal:

```sh
sudo rm /etc/sudoers.d/bettery
```

### Fragen und Fehler

Schreib gern ein [Issue](https://github.com/eayzzn/bettery-app/issues), auch auf Deutsch. Nenn deine macOS-Version, deinen Mac und was passiert ist.

---

© 2026 eayzzn. Bettery is free to use. The source code is not public. Bettery contains [Sparkle](https://sparkle-project.org) ([licence](licenses/Sparkle.txt)).

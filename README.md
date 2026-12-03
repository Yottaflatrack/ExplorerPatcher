<a id="top"></a>

<div align="center">

# ExplorerPatcher

**Bring back the Windows 10 taskbar, Start menu and Alt+Tab — on Windows 11.**

A single utility that restores the shell behaviour Microsoft removed. No reboot, no registry scripts,
one installer and a settings window that makes sense.

[![Version](https://img.shields.io/badge/version-22621.4746.66.2-2ea043?style=for-the-badge&labelColor=0d1117)](#download)
[![License](https://img.shields.io/badge/license-GPL--2.0-2ea043?style=for-the-badge&labelColor=0d1117)](#license)
[![Platform](https://img.shields.io/badge/platform-Windows%2011-1f6feb?style=for-the-badge&labelColor=0d1117)](#download)

[![Download](https://img.shields.io/badge/⬇_Download_ep_setup.exe-2ea043?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)

[English](#top) · [Deutsch](#deutsch) · [Français](#francais)

</div>

---

## Why people install it

Windows 11 replaced a taskbar that worked with one that hides labels, merges buttons and moves the
clock around. ExplorerPatcher puts the old one back — and lets you keep the parts of Windows 11 you
actually like.

Pick a style per monitor: Windows 10 taskbar with labels and small icons, Windows 11 centred icons, or a
hybrid. The choice survives updates and is stored in a readable INI file.

## What you can change

- **Taskbar** — Windows 10 or 11 style, labels, small icons, position, clock with seconds, tray overflow
- **Start menu** — Windows 10 Start (with live tiles) or the Windows 11 one
- **Alt+Tab** — Windows 10 switcher with thumbnails, or the Windows 11 one
- **File Explorer** — ribbon or command bar, details pane, classic context menu
- **Task view / Timeline** — restore on systems where Microsoft removed it
- **Weather widget** — bring back or remove
- **Per-monitor DPI** — each display gets its own setting

## Download

| Format | File | Best for |
| --- | --- | --- |
| **Installer** | `ep_setup.exe` | One-click install, adds the settings entry, auto-update |
| **Portable** | `ExplorerPatcher-22621.4746.66.2-portable.zip` | No installation, unpack and run, easy rollback |

Get the latest build: **[Releases →](../../releases/latest)**

## Install

**Installer**

1. Download `ep_setup.exe` and run it.
2. Explorer restarts automatically — **no reboot needed**.
3. Right-click the taskbar → **Properties** to open the settings window.

**Portable**

1. Download and unpack `ExplorerPatcher-22621.4746.66.2-portable.zip`.
2. Run `ep_setup.exe` from the folder — the portable package keeps its files next to the EXE.
3. Use **Properties → Advanced** to remove it later without touching the rest of the system.

> SmartScreen may warn about an unknown publisher: **More info → Run anyway**.

## Compatibility

| Windows build | Status |
| --- | --- |
| 22H2 (22621) | Supported |
| 23H2 (22631) | Supported |
| 24H2 (26100) | Supported |
| 25H2 (26200) | Supported |
| Windows 10 (19045) | Works, but not the target |

## FAQ

<details>
<summary><b>Will a Windows update break it?</b></summary>
Major feature updates usually reset the shell and can load the wrong symbols. ExplorerPatcher detects
the new build on startup, downloads matching symbols and reapplies the settings. If something looks off
after an update, open <b>Properties → Advanced → Restart Explorer</b> once.
</details>

<details>
<summary><b>Is it safe? It patches explorer.exe.</b></summary>
It injects a DLL into Explorer at logon, the same technique used by shell extensions. Nothing is written
outside <code>%APPDATA%\ExplorerPatcher</code> and the uninstaller removes everything.
</details>

<details>
<summary><b>Why does SmartScreen block ep_setup.exe?</b></summary>
The installer is not code-signed with an EV certificate. Click <b>More info → Run anyway</b>.
</details>

<details>
<summary><b>Does it work on Windows 10?</b></summary>
Yes, though the target is Windows 11. On Windows 10 most options are no-ops because the original shell
is already there.
</details>

<details>
<summary><b>Can I keep the Windows 11 Start menu but the Windows 10 taskbar?</b></summary>
Yes — the settings are independent. That combination is the most common one in the issue tracker.
</details>

<details>
<summary><b>How do I uninstall?</b></summary>
Run <i>Settings → Apps → ExplorerPatcher → Uninstall</i>, or `ep_setup.exe /uninstall`. The taskbar
returns to the stock Windows 11 layout immediately.
</details>

## Feedback

Windows build numbers, screenshots and logs (Properties → Advanced → Export log) make bug reports
actionable — see [Issues](../../issues).

## License

GPL-2.0. Based on the original [ExplorerPatcher](https://github.com/valinet/ExplorerPatcher) project by
valinet.

---

<a id="deutsch"></a>
## 🇩🇪 Deutsch

**ExplorerPatcher — Windows-10-Taskleiste, Startmenü und Alt+Tab zurück auf Windows 11.**

Ein einziges Tool, kein Neustart, keine Registry-Skripte: Installer ausführen, Explorer startet neu,
fertig. Die Einstellungen gelten pro Monitor und überleben Windows-Updates.

**Du kannst ändern**

- Taskleiste: Windows-10- oder Windows-11-Stil, Beschriftungen, kleine Symbole, Uhr mit Sekunden
- Startmenü: Windows 10 (mit Kacheln) oder Windows 11
- Alt+Tab: Umschalter mit Vorschaubildern
- Datei-Explorer: Ribbon oder Befehlsleiste, klassisches Kontextmenü
- Wetter-Widget, Taskansicht und Infobereich

**Installation**

1. Installer oder portables ZIP von den **[Releases](../../releases/latest)** laden.
2. Installer ausführen — der Explorer startet automatisch neu.
3. Rechtsklick auf die Taskleiste → **Eigenschaften**.

> Bei SmartScreen: **Weitere Informationen → Trotzdem ausführen**.

[⬆️ English](#top) · [Français](#francais)

---

<a id="francais"></a>
## 🇫🇷 Français

**ExplorerPatcher — retrouvez la barre des tâches, le menu Démarrer et Alt+Tab de Windows 10 sous Windows 11.**

Un seul outil, aucun redémarrage, aucun script de registre : lancez l'installateur, l'Explorateur
redémarre, c'est terminé. Les réglages s'appliquent par écran et survivent aux mises à jour.

**Ce que vous pouvez modifier**

- Barre des tâches : style Windows 10 ou 11, étiquettes, petites icônes, horloge avec secondes
- Menu Démarrer : Windows 10 (avec tuiles) ou Windows 11
- Alt+Tab : commutateur avec aperçus
- Explorateur de fichiers : ruban ou barre de commandes, menu contextuel classique
- Widget météo, vue Tâches et zone de notification

**Installation**

1. Téléchargez l'installateur ou le ZIP portable depuis les **[Releases](../../releases/latest)**.
2. Lancez l'installateur — l'Explorateur redémarre automatiquement.
3. Clic droit sur la barre des tâches → **Propriétés**.

> SmartScreen : **Informations complémentaires → Exécuter quand même**.

[⬆️ English](#top) · [Deutsch](#deutsch)
 
 
 
 
 
 
 
 
 
 
 
 
 

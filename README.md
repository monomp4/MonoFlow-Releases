# Mono Flow

Mono Flow ist der Launcher für Mono-Programme unter Windows. Damit installierst, öffnest und aktualisierst du **Mono Clicker**. MonoStudio und MonoSounds folgen später („Coming Soon“).

Dieses Repository enthält nur die fertigen Release-Dateien und die signierte Update-Liste. Der Quellcode ist nicht öffentlich.

## Download (1.6.0)

**[Mono Flow Setup herunterladen](https://github.com/monomp4/MonoFlow-Releases/releases/download/v1.6.0/Mono-Flow-Setup-1.6.0-x64.exe)** (Windows 10 ab Version 2004 und Windows 11, 64 Bit)

Älterer PC mit 32-Bit-Windows? [32-Bit-Version herunterladen](https://github.com/monomp4/MonoFlow-Releases/releases/download/v1.6.0/Mono-Flow-Setup-1.6.0-x86.exe)

Alle Dateien und frühere Versionen stehen unter [Releases](https://github.com/monomp4/MonoFlow-Releases/releases).

| Datei | Wofür |
|---|---|
| `Mono-Flow-Setup-<Version>-x64.exe` | **Der Download:** Mono Flow einrichten (64 Bit; `-x86.exe` für 32-Bit-Windows) |
| `Mono-Flow-<Version>-windows-x64.zip`, `Mono-Clicker-<Version>-windows-x64.zip` (und `-x86.zip`) | Update-Pakete, die Mono Flow selbst lädt und prüft. Kein eigener Download. |
| `SHA256SUMS.txt` | Prüfsummen aller Dateien |
| `LIESMICH.txt` | Anleitung |

## So geht's

1. Setup herunterladen und starten.
2. Windows zeigt eventuell „Der Computer wurde durch Windows geschützt“ (siehe unten). Dann **Weitere Informationen → Trotzdem ausführen**.
3. **Einrichten** wählen (Pflicht). Mono Flow richtet sich für deinen Benutzer ein, ohne Administratorrechte, mit Startmenü-Eintrag und auf Wunsch mit Desktop-Verknüpfung.
4. In Mono Flow bei Mono Clicker auf **Installieren** klicken.

Updates für Mono Flow und Mono Clicker kommen danach automatisch über Mono Flow. Ein erneuter Download ist nicht nötig.

## Warum warnt Windows?

Die Programme sind **nicht** mit einem kostenpflichtigen Windows-Code-Signing-Zertifikat (Authenticode) signiert. Deshalb kennt Windows SmartScreen sie noch nicht.

Unabhängig davon ist jede **Update-Liste kryptografisch signiert** (ECDSA P-256). Mono Flow und Mono Clicker nehmen nur Updates an, deren Signatur zum fest eingebauten Schlüssel passt. Jedes Paket wird zusätzlich über Größe und SHA-256 geprüft.

Diese Update-Signatur ersetzt kein Windows-Zertifikat.

Wer sichergehen will, vergleicht die Prüfsumme der heruntergeladenen Datei mit `SHA256SUMS.txt`:

```powershell
Get-FileHash .\Mono-Flow-Setup-1.6.0-x64.exe
```

## Deinstallieren

Windows-Einstellungen → Apps → Installierte Apps → Mono Flow. Mono Clicker lässt sich in Mono Flow über „···“ entfernen.

## Lizenz

Mono Flow und Mono Clicker sind kostenlose, proprietäre Software (Freeware) von Monoo: private und gewerbliche Nutzung erlaubt, Verkauf nur mit Zustimmung. Die vollständigen Nutzungsbedingungen und Drittanbieterlizenzen stehen in `LIZENZEN.txt` im jeweiligen Programmordner. Impressum: [monomp4.github.io/mono-clicker](https://monomp4.github.io/mono-clicker/impressum.html).

## Download-Zahlen

Mono Flow zeigt unter „Statistik“, wie oft die Programme insgesamt heruntergeladen wurden. Die Zahlen kommen direkt von GitHub und zählen Downloads, nicht Personen.

---

## English

Mono Flow is the Windows launcher for Mono programs: it installs, opens and updates **Mono Clicker**.

[Download the Mono Flow setup](https://github.com/monomp4/MonoFlow-Releases/releases/download/v1.6.0/Mono-Flow-Setup-1.6.0-x64.exe) (Windows 10 version 2004 or later and Windows 11, 64-bit; [32-bit version](https://github.com/monomp4/MonoFlow-Releases/releases/download/v1.6.0/Mono-Flow-Setup-1.6.0-x86.exe)), run it and choose **Set up**. No administrator rights are needed.

The programs are not Authenticode code-signed, so Windows SmartScreen may warn: choose “More info → Run anyway”. Updates, however, are accepted only from a list signed with our own key and are checked by SHA-256.

Mono Flow and Mono Clicker are free proprietary software (freeware) by Monoo; terms of use are in `LIZENZEN.txt`. This repository contains release files only; the source code is private.

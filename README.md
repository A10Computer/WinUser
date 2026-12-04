<div align="center">

<img src="assets/logo.png" width="110" alt="Alpha10 WinUser Logo">

# Alpha10 WinUser

**Benutzerverwaltung für Windows 10 / 11 – lokal, remote & Active Directory**

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4)
![Version](https://img.shields.io/badge/Version-2.1.0-blue)
![Kostenlos](https://img.shields.io/badge/Preis-kostenlos-16A34A)

[**Download WinUser.exe**](release/WinUser.exe) ·

<br>

<img src="docs/screenshots/users.png" alt="Benutzerübersicht" width="900">

</div>

---

## Funktionen

### Lokale Benutzer – auch auf Remote-PCs
- Liest **alle** Konten aus: normale, integrierte (Administrator, Gast, DefaultAccount, WDAGUtilityAccount), deaktivierte und **auf dem Anmeldebildschirm ausgeblendete** Konten
- Zeigt zusätzlich **Benutzerprofile ohne lokales Konto**: Domänen-, Entra-ID- (Azure AD) und **verwaiste Profile**
- Benutzer **anlegen, bearbeiten, umbenennen und löschen** (optional inkl. Benutzerprofil)
- Aktivieren / Deaktivieren, Entsperren, Kennwort setzen (mit sicherem Kennwort-Generator)
- Administratorrechte, Ausblenden vom Anmeldebildschirm, Kennwortrichtlinien per Schalter
- Gruppenmitgliedschaften pflegen
- **Anmeldeverlauf** je Benutzer aus dem Sicherheitsprotokoll: erfolgreiche und fehlgeschlagene Anmeldungen, Kontosperren, Anmeldeart, Herkunft (PC/IP) und Fehlergrund im Klartext
- **Inaktive Konten** finden (30–365 Tage) und gesammelt deaktivieren
- **Remote-Verwaltung** anderer PCs im Netzwerk – optional mit abweichenden Anmeldedaten, **ohne WinRM**

### Sicherheits-Check
- Prüft den Zielrechner auf typische Schwachstellen und bietet, wo sinnvoll, eine Korrektur per Klick (immer mit Bestätigung):
  aktives Gastkonto, Konten ohne Kennwortpflicht, **ausgeblendete Administratoren**, aktiver integrierter Administrator, zu viele Admins, alte Admin-Kennwörter, inaktive Konten, verwaiste Profile, fehlende Kennwort-Mindestlänge, fehlende Kontosperre, **automatische Anmeldung mit Klartext-Kennwort**, leere Kennwörter übers Netzwerk, abgeschaltete UAC
- Anzeige der Kennwort- und Sperrrichtlinie

### Profile aufräumen
- Alle Benutzerprofile mit **Größe** (auch remote), Typ und letzter Nutzung
- Verwaiste und lange ungenutzte Profile filtern, auswählen und gesammelt löschen – angemeldete und das eigene Profil sind geschützt

### Gruppen, Sitzungen, System
- Lokale Gruppen anlegen, umbenennen, löschen, Mitglieder hinzufügen/entfernen (auch verwaiste SIDs)
- Angemeldete Sitzungen (Konsole & RDP) anzeigen, trennen oder abmelden
- Systeminformationen des Zielrechners

### Active Directory
- Verbindung zur Domäne **direkt über LDAP – kein RSAT nötig**
- **Benutzer:** OU-Baum, Suche, anlegen / bearbeiten / löschen, aktivieren, entsperren, Kennwort setzen, Gruppen, zwischen OUs verschieben, inaktive Konten gesammelt deaktivieren
- **Gruppen:** anlegen (Bereich & Typ), Beschreibung, Mitglieder (Benutzer, Gruppen, Computer) hinzufügen/entfernen, löschen – Systemgruppen sind geschützt
- **Computer:** Liste mit Betriebssystem und letzter Aktivität, aktivieren/deaktivieren, verschieben, löschen, inaktive Computer finden und **direkt als Remote-Ziel öffnen**

### Komfort & Sicherheit
- Modernes Dark-/Light-Design, Suche (Strg+F), Filter, Sortierung, Aktualisieren (F5)
- CSV- (Excel) und HTML-Export
- **Änderungsprotokoll** aller Aktionen (lokal, `%LOCALAPPDATA%\Alpha10\WinUser\audit.log`)
- Schutzmechanismen: kein Aussperren des eigenen Kontos, Schutz des letzten Administrators, Warnungen bei integrierten Konten und privilegierten Gruppen, Löschen nur nach Eingabe des Namens
- Generierte Kennwörter werden **nicht** im Windows-Zwischenablageverlauf / in der Cloud gespeichert
- Keine Telemetrie, keine Internetverbindung (außer dem optionalen Ko-fi-Link)

<p align="center">
  <img src="docs/screenshots/security.png" width="440" alt="Sicherheits-Check">
  <img src="docs/screenshots/profiles.png" width="440" alt="Profile aufräumen">
  <img src="docs/screenshots/ad-groups.png" width="440" alt="AD-Gruppen">
  <img src="docs/screenshots/ad-computers.png" width="440" alt="AD-Computer">
  <img src="docs/screenshots/history.png" width="440" alt="Anmeldeverlauf">
  <img src="docs/screenshots/users-light.png" width="440" alt="Helles Design">
</p>

## Systemvoraussetzungen

| | |
|---|---|
| Betriebssystem | Windows 10 / 11 (Server 2016+ funktioniert ebenfalls) |
| Laufzeit | .NET Framework 4.8 – auf Windows 10/11 bereits vorinstalliert |
| Rechte | Administrator (wird beim Start per UAC angefordert) |
| Remote | SMB/RPC + WMI erreichbar, Adminrechte auf dem Ziel |
| Active Directory | Netzwerkzugriff auf einen Domänencontroller, passende AD-Rechte |

Keine Installation nötig – `WinUser.exe` einfach starten.

## Remote-Verwaltung – Hinweise

- Firewall-Regeln **„Datei- und Druckerfreigabe (SMB)“** und **„Windows-Verwaltungsinstrumentation (WMI)“** auf dem Zielrechner aktivieren.
- In Arbeitsgruppen filtert Windows die Adminrechte lokaler Konten bei Remotezugriff (Remote-UAC). Abhilfe: auf dem Ziel `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\LocalAccountTokenFilterPolicy = 1 (DWORD)` oder ein Domänenkonto verwenden.
- Sitzungen remote abfragen: `HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\AllowRemoteRPC = 1`.
- Anmeldeverlauf remote: Firewallregel **„Remote-Ereignisprotokollverwaltung“** auf dem Ziel aktivieren.
- Profilgrößen remote: Zugriff auf die Administratorfreigabe `C$` des Zielrechners.

## Selbst bauen

Es wird nur der in Windows enthaltene C#-Compiler benötigt (kein Visual Studio / SDK):

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

Ergebnis: `release\WinUser.exe`. Mit `-Dev` entsteht eine Testversion ohne UAC-Anforderung unter `build\`.

### Selbsttest

```powershell
.\release\WinUser.exe --selftest "$env:USERPROFILE\Desktop\WinUser-Selbsttest.txt"
```

Legt temporär Testkonten und eine Testgruppe an, prüft alle lokalen Schreibfunktionen (inkl. echter Anmeldung mit dem gesetzten Kennwort), Richtlinien, Sicherheits-Check, Profile und Anmeldeverlauf durch Zurücklesen und entfernt anschließend alles wieder. Richtlinien werden dabei nur mit ihren aktuellen Werten zurückgeschrieben. Der Bericht landet in der angegebenen Datei.

### Projektstruktur

```
src/            Quellcode (C# / WPF)
  Native.cs        Windows-APIs (NetAPI32, WTS, MPR, DWM)
  LocalService.cs  Lokale & Remote-Benutzer, Gruppen, Profile, Sitzungen, Protokoll
  LocalExtras.cs   Sicherheits-Check, Richtlinien, Profile, Anmeldeverlauf
  AdService.cs     Active Directory über LDAP (Benutzer, Gruppen, Computer)
  SelfTest.cs      Selbsttest (--selftest)
  MainController.cs, Dialogs.cs, App.cs   Oberfläche & Logik
  Theme.xaml, MainWindow.xaml             Design
assets/         Logo & Icon
docs/           Anleitung DE+EN (PDF) & Screenshots
release/        Fertige WinUser.exe
```

## Unterstützen

Wenn dir das Tool hilft, freue ich mich über einen Kaffee: **[ko-fi.com/alpha10](https://ko-fi.com/alpha10)** ❤️

---

## Haftungsausschluss

Dieses Tool greift mit Administratorrechten auf sensible Systemfunktionen zu – unter anderem Benutzerkonten, Kennwörter, Gruppenmitgliedschaften und Benutzerprofile. Trotz sorgfältiger Entwicklung kann keine Garantie für Fehlerfreiheit übernommen werden. Die Nutzung erfolgt vollständig auf eigenes Risiko. Für Datenverlust, versehentlich gelöschte oder gesperrte Konten sowie sonstige Schäden durch die Nutzung dieses Tools wird keine Haftung übernommen.

<div align="center">

© Alpha10.de — Private nicht gewerbliche Nutzung erlaubt! - All rights reserved

</div>

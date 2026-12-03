# tmux-config

[English](README.md) | **Deutsch**

Benutzerfreundliche tmux-Konfiguration für den Admin-Alltag: Rechtsklick-Menüs, eingebaute Hilfe (F1), informative Statusleiste. Alle Standard-Tasten von tmux funktionieren weiterhin.

In zwei Sprachen verfügbar (Menüs, Hilfe, Statusleiste):

| Datei | Sprache |
|---|---|
| [`tmux.conf.de`](tmux.conf.de) | Deutsch |
| [`tmux.conf.en`](tmux.conf.en) | English |

## Installation

```bash
cp ~/.tmux.conf ~/.tmux.conf.bak 2>/dev/null   # vorhandene Konfiguration sichern
curl -fsSL https://raw.githubusercontent.com/mrAibo/tmux-config/main/tmux.conf.de -o ~/.tmux.conf
tmux kill-server; tmux                          # Achtung: beendet alle laufenden Sitzungen
```

Die Datei muss als `~/.tmux.conf` installiert werden (die F1-Hilfe liest sie von dort). tmux liest sie nur beim Start des Servers; spätere Änderungen lädst du mit **Prefix r** nach.

**Voraussetzung:** tmux ≥ 3.2 für alle Funktionen (getestet mit 3.3a und 3.4). Ab 2.4 läuft die Grundkonfiguration; Menüs und Popup-Hilfe fallen dann weg.

## Funktionen

| | |
|---|---|
| **Prefix** | `Ctrl+a` **und** `Ctrl+b` (zweimal drücken = Taste an die Shell) |
| **Hilfe** | `F1` – Übersicht aller Tasten im Popup (`q` schließt) |
| **Rechtsklick ins Pane** | Menü: Wort/Zeile kopieren, einsetzen, teilen, Zoom, SYNC, Maus aus |
| **Rechtsklick auf Statusleiste** | Menü: Fenster, Sitzungen (wählen/neu/wechseln/trennen), Ausgabe speichern, Mitschnitt, SSH in neuem Pane |
| **Statusleiste** | Load, RAM, Root-Platte, user@host; Hinweise PREFIX / SYNC / ZOOM / REC / KOPIEREN / MAUS AUS |
| **Warnungen** | Load gelb über der Zahl der CPU-Kerne; Root-Platte gelb ab 80 %, rot ab 90 % |
| **Panes** | Titelzeile je Pane (Nummer, Programm, Verzeichnis bzw. ssh-Server) bei geteiltem Fenster; inaktive Panes abgedunkelt; rote Rahmen bei SYNC |
| **Maus** | Pane wählen, Rand ziehen, scrollen, Fenster in der Leiste anklicken |

Die Menüs öffnen beim **Loslassen** der rechten Maustaste und bleiben offen – funktioniert auch in Terminals, die keine Mausbewegungen melden (z. B. Royal TS).

## Kopieren & Einfügen mit der Windows-Zwischenablage

Bei eingeschalteter Maus bekommt tmux jeden Klick, das Einfügen per Rechtsklick des Terminals geht dann nicht. Mit **Prefix m** (oder Rechtsklick → *Maus aus*) bekommt das Terminal die Maus zurück: markieren = kopieren, Rechtsklick = einfügen, wie ohne tmux. Die Statusleiste zeigt **MAUS AUS**; **Prefix m** schaltet zurück.

In tmux Kopiertes wird zusätzlich per OSC 52 an die Windows-Zwischenablage geschickt, falls das Terminal das unterstützt.

## Wichtigste Tasten

| Taste | Aktion |
|---|---|
| `Prefix \|` oder `%` | teilen nebeneinander |
| `Prefix -` oder `"` | teilen untereinander |
| `Alt` + Pfeil | Pane wechseln (ohne Prefix) |
| `Shift` + ←/→ | Fenster wechseln (ohne Prefix) |
| `Prefix S` | Eingabe an alle Panes (SYNC) an/aus |
| `Prefix s` | Sitzungen wählen |
| `Prefix m` | Maus an/aus (Windows-Copy/Paste) |
| `Prefix [` | Kopiermodus (vi: `v` markieren, `y` kopieren) |
| `Prefix r` | Konfiguration neu laden |

Die vollständige Übersicht zeigt `F1`. Der Hilfetext steht in der Konfigurationsdatei selbst (Zeilen mit `##`).

## Lizenz

[MIT](LICENSE)

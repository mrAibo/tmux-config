# tmux-config

Benutzerfreundliche tmux-Konfiguration für den Admin-Alltag: Rechtsklick-Menüs, eingebaute Hilfe (F1), informative Statusleiste. Alle Standard-Tasten von tmux funktionieren weiterhin.

## Installation

```bash
cp ~/.tmux.conf ~/.tmux.conf.bak 2>/dev/null   # vorhandene Konfiguration sichern
curl -fsSL https://raw.githubusercontent.com/mrAibo/tmux-config/main/.tmux.conf -o ~/.tmux.conf
tmux kill-server; tmux                          # Achtung: beendet alle laufenden Sitzungen
```

tmux liest die Datei nur beim Start des Servers. Spätere Änderungen lädst du mit **Prefix r** nach.

**Voraussetzung:** tmux ≥ 3.2 für alle Funktionen (getestet mit 3.3a und 3.4). Ab 2.4 läuft die Grundkonfiguration; Menüs und Popup-Hilfe fallen dann weg.

## Funktionen

| | |
|---|---|
| **Prefix** | `Ctrl+a` **und** `Ctrl+b` (zweimal drücken = Taste an die Shell) |
| **Hilfe** | `F1` – Übersicht aller Tasten im Popup (`q` schließt) |
| **Rechtsklick ins Pane** | Menü: Wort/Zeile kopieren, einsetzen, teilen, Zoom, SYNC |
| **Rechtsklick auf Statusleiste** | Menü: Fenster, Sitzungen (wählen/neu/wechseln/trennen), Ausgabe speichern, Mitschnitt, SSH in neuem Pane |
| **Statusleiste** | Load, RAM, Root-Platte, user@host; Hinweise PREFIX / SYNC / ZOOM / REC / KOPIEREN |
| **Maus** | Pane wählen, Rand ziehen, scrollen, Fenster in der Leiste anklicken |

Die Menüs öffnen beim **Loslassen** der rechten Maustaste und bleiben offen – funktioniert auch in Terminals, die keine Mausbewegungen melden (z. B. Royal TS).

## Wichtigste Tasten

| Taste | Aktion |
|---|---|
| `Prefix \|` oder `%` | teilen nebeneinander |
| `Prefix -` oder `"` | teilen untereinander |
| `Alt` + Pfeil | Pane wechseln (ohne Prefix) |
| `Shift` + ←/→ | Fenster wechseln (ohne Prefix) |
| `Prefix S` | Eingabe an alle Panes (SYNC) an/aus |
| `Prefix s` | Sitzungen wählen |
| `Prefix [` | Kopiermodus (vi: `v` markieren, `y` kopieren) |
| `Shift` + Maus | Terminal-eigene Auswahl → Windows-Zwischenablage |
| `Prefix r` | Konfiguration neu laden |

Die vollständige Übersicht zeigt `F1`. Der Hilfetext steht in der `.tmux.conf` selbst (Zeilen mit `##`).

## Lizenz

[MIT](LICENSE)

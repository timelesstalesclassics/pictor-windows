## Pictor für Windows

Bilder aus einer Beschreibung erzeugen – auf der eigenen Grafikkarte, ohne Konto, ohne Kosten je Bild.
Beschreibungen und Bilder bleiben auf dem Rechner.

**Voraussetzungen:** Windows 10 oder 11 (64 Bit), Grafikkarte von AMD oder NVIDIA mit etwa 8 GB Speicher
und aktuellem Treiber, Prozessor mit AVX2, rund 10 GB freier Platz (mit Clips 18 GB, mit Hauserkennung noch 6 GB mehr). Keine Administratorrechte.

### Installieren und aktualisieren

In **PowerShell** (Startmenü → „PowerShell“) eingeben:

```powershell
irm https://github.com/timelesstalesclassics/pictor-windows/releases/latest/download/installieren.ps1 | iex
```

Das Skript prüft die Prüfsummen gegen das Manifest des Releases, legt Pictor nach
`%LOCALAPPDATA%\Programs\Pictor` und trägt es im Startmenü und unter *Einstellungen → Apps* ein (dort auch
entfernen). Ist Claude Desktop installiert, fragt es, ob Pictor dort als Verbindung eingetragen werden soll.

Ab dem ersten Start lädt Pictor im Hintergrund von selbst einmalig 6,8 GB (nur solange es geöffnet ist;
beim nächsten Start geht es weiter). Bilder lassen sich schon einreihen, sie starten danach. Geladen werden die Modelle von
huggingface.co, den Rechenkern aus diesem Repo. Alles wird mit Prüfsummen geprüft. Danach rechnet Pictor
ohne Internet.

**Updates:** „?“ (Hilfe) → „Nach Updates suchen“ → „Jetzt aktualisieren“ → „Neu starten“. Pictor lädt nur nach
Klick und spielt nur Versionen mit gültiger Signatur des Herausgebers ein. „Zurück auf …“ schaltet auf die
vorige Version.

### Bedienen

Motiv, Umgebung, Licht und Stil beschreiben, Format und Größe wählen, „Bild erzeugen“ (Strg+Enter).
Englische Beschreibungen versteht das Modell am genauesten. „4-fach vergrößern“ macht aus einem fertigen
Bild eines in 4K und mehr. Die Bilder liegen unter *Bilder\Pictor*.

„Animieren“ macht aus einem Bild einen kurzen Clip (2 bis 5 Sekunden, MP4, ohne Ton). Beim ersten Mal lädt
Pictor dafür nach Bestätigung einmalig weitere 7,9 GB; wer nur Bilder macht, braucht sie nicht. „Verlängern“ rechnet einen Clip ab seinem letzten Bild weiter (bis
30 Sekunden), „Endlosschleife“ macht ihn in Sekunden endlos: vor und zurück oder weich überblendet.

„Ausbessern“ öffnet ein Bild zum Nachbessern: Rahmen um die Stelle ziehen, dann „Entfernen“ (baut sie aus der Umgebung nach,
dauert Sekunden) oder beschreiben, was dort stattdessen sein soll, und „Ersetzen“. Dafür lädt Pictor einmalig ein
Zusatzmodell (2 GB). Am besten auf Englisch, mit Stil und
Licht des Bildes, und nur ein Ding auf einmal; „solid walls“ wirkt besser als „windowless“. Mit Umschalt lassen sich mehrere Stellen
markieren und zusammen entfernen. Folgt das Neue zu sehr den Nachbarn (Giebeldach statt flachem Dach), hilft „Wie beschrieben“. Außerhalb der Stelle bleibt alles gleich, und das Original bleibt erhalten. Bilder von der Festplatte (PNG,
JPEG) holt „Bild öffnen …“ in die Galerie.

„Haus (IFC)“ macht aus dem Bild eines Hauses ein Gebäudemodell. „Automatisch erkennen“ setzt Ecken, Geschosse und
Fenster mit einem Sehmodell auf deinem Rechner (lädt einmalig 5,8 GB, danach etwa eine Minute je Haus). Alles lässt
sich nachziehen oder ganz von Hand setzen: sechs Punkte je Geschoss auf die Hausecken, Fenster als Rahmen. „Im IFC Viewer öffnen“ legt die Datei
neben das Bild und zeigt sie an. Die Maße sind geschätzt und ersetzen kein Aufmaß.

Geht etwas schief: `pictor.log`, `rechenkern.log` und `sehen.log` in `%LOCALAPPDATA%\Pictor`.

### Steuerung durch Claude (Claude Desktop)

Das Installationsskript trägt die Verbindung auf Wunsch ein. Von Hand: *Einstellungen → Entwickler →
Konfiguration bearbeiten*, in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "pictor": {
      "command": "C:\\Users\\<Name>\\AppData\\Local\\Programs\\Pictor\\pictor.exe",
      "args": ["mcp"]
    }
  }
}
```

Pictor muss geöffnet sein und fragt im Fenster, ob Claude steuern darf. Die Freigabe endet nach 10 Minuten
ohne Anfrage oder mit „Claude steuert ×“. Die Verbindung ist nur lokal.

### Lizenzen

`LIZENZ.txt` und `DRITTANBIETER.txt` liegen jedem Release bei. Der Rechenkern ist
[stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) (MIT). Die Modelle stehen unter
Apache 2.0, BSD-3-Clause und MIT.

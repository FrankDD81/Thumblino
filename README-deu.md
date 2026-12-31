# Thumblino

Thumblino ist ein Bildkatalog und Foto-Manager für Linux und Windows, geschrieben in Rust. Das Programm befindet sich in aktiver Entwicklung und ist eine **Alpha-Version**. Funktionen können sich ändern, und Datenverlust ist nicht ausgeschlossen. Bewahre Sicherungskopien Deiner Bilder und Deines Katalogs auf.

## Herkunft und Haftungsausschluss

Thumblino ist von ThumbsPlus inspiriert. Es ist eine vollständige Neuentwicklung in Rust und **kein** offizieller Nachfolger, keine Portierung und kein verbundenes Produkt von ThumbsPlus. Es besteht keine Verbindung zu den Herstellern von ThumbsPlus.

## Wichtigste Funktionen

- Bildordner im Baum mit Vorschaubildern verwalten, auch auf Wechseldatenträgern und Netzlaufwerken.
- Bilder in einer lokalen SQLite-Datenbank katalogisieren; Änderungen werden bei späteren Läufen wieder erkannt.
- Bilder mit Bewertungen, Stichwörtern, Beschreibungen und Farbetiketten ordnen.
- Metadaten in XMP-Sidecar-Dateien und eingebettete Metadaten lesen und schreiben.
- Bilder suchen, filtern, sortieren und vergleichen.
- Ausgeprägte Ähnlichkeitssuche: Bilder finden, die sich ähneln – mit Perceptual Hashes (einstellbarer Farbanteil), KI-Modellen (DINOv2, CLIP) oder Gesichtserkennung. Außerdem lässt sich ein Ordner nach Ähnlichkeit sortieren.
- Bilder ansehen, Diashows abspielen und einzelne Bilder bearbeiten (drehen, zuschneiden, Größe ändern, anpassen, rote Augen entfernen).
- Stapelverarbeitung, Dublettensuche und Exportfunktionen.
- Optionale Update-Prüfung auf GitHub.

## Download und Bauen

Fertige Dateien für Linux und Windows liegen für jede Version in `dist/`. Zum Bauen aus dem Quelltext brauchst Du Rust und Cargo:

```
cargo build --release --offline
```

## Lizenz

Thumblino steht unter GPL-3.0-only. Siehe `LICENSE` und `licenses/`.

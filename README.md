# Tresor-Ausdruck

Druckt einen **Bitwarden- oder Vaultwarden-Tresor** als Papier-Sicherung aus: den ganzen Tresor nach Kategorien geordnet oder einzelne Einträge als kleine Karte in A4, A5, A6 oder A7.

Eine einzige HTML-Datei, die offline im Browser läuft. Keine Installation, kein Server, keine Abhängigkeiten.

![Oberfläche mit Vorschau](docs/oberflaeche.png)

## Funktionen

- **Kategorisierter Ausdruck** nach Ordnern oder Eintragstyp, mit Inhaltsverzeichnis
- **Alle Eintragstypen**: Anmeldungen, Zahlungskarten, Identitäten, sichere Notizen, SSH-Schlüssel, dazu eigene Felder, TOTP-Schlüssel, frühere Passwörter und Metadaten
- **Einzelne Einträge auswählen** mit Suche
- **Papierformate A4 bis A7**, direkt oder als **A4-Schneidebogen** mit Schnittlinien (2, 4 oder 8 Karten pro Bogen)
- **Umfang „Kompakt“** für kleine Karten
- **Lesbare Passwörter**: Ziffern blau, Sonderzeichen rot, Leerzeichen als `␣`, Zeichenanzahl unter jedem Passwort
- **Kategorie-Symbole**, die aus dem Ordnernamen erkannt werden und sich anpassen lassen
- **Warnung**, wenn ein Eintrag nicht auf seine Karte passt, statt ihn still abzuschneiden

![A4-Schneidebogen mit acht A7-Karten](docs/schneidebogen-a7.png)

## Benutzung

1. [`Tresor-Ausdruck.html`](Tresor-Ausdruck.html) herunterladen (Seite öffnen, dann „Download raw file“).
2. In Bitwarden oder Vaultwarden den Tresor exportieren, Format **„.json“** (nicht verschlüsselt).
3. `Tresor-Ausdruck.html` lokal im Browser öffnen (getestet mit Microsoft Edge) und die Exportdatei hineinziehen.
4. Auswahl und Format wählen, drucken.
5. Die Exportdatei danach löschen, auch aus Downloads und Papierkorb.

Zum Ausprobieren ohne eigene Daten liegt eine Datei mit erfundenen Einträgen in [`beispiel/beispiel-export.json`](beispiel/beispiel-export.json).

Im Druckdialog: Skalierung **100 %**, **Kopf- und Fußzeilen aus**, **Hintergrundgrafiken an**. Weitere Hinweise stehen in der Hilfe des Tools.

## Sicherheit

- Die Seite läuft vollständig lokal. Eine Content-Security-Policy sperrt alle Netzwerkzugriffe; die Seite kann technisch nichts nachladen oder senden.
- Die Daten liegen nur im Arbeitsspeicher und verschwinden beim Schließen der Seite.
- Keine externen Bibliotheken. Die Symbole sind direkt in der Datei eingebettet.
- **Nutze die Datei lokal**, nicht über eine fremde Webseite. Wer möchte, kann den Quelltext vor der Nutzung prüfen; alles steht in der einen Datei.
- Ein Ausdruck aller Passwörter ist so wertvoll wie der Tresor selbst. Verwahre ihn entsprechend sicher.

Nicht gedruckt werden die privaten Schlüssel von Passkeys, da sie vom Papier nicht nutzbar sind.

## Mitmachen

Fehler und Ideen gern als [Issue](../../issues). Bei Fehlermeldungen bitte den Text aus „Details kopieren“ mitschicken, er enthält Version und Zeitpunkt, aber keine Tresordaten. **Niemals echte Exportdateien oder Passwörter in Issues hochladen.**

## Lizenz

[MIT](LICENSE) für den Code dieses Projekts.

Die eingebetteten Symbole stammen von [Lucide](https://lucide.dev) (ISC-Lizenz, einige aus Feather unter MIT). Die Lizenztexte stehen im Kopf von `Tresor-Ausdruck.html`.

Dieses Projekt ist nicht mit Bitwarden Inc. verbunden. Bitwarden ist eine Marke von Bitwarden Inc.

---

### English summary

Single-file, offline HTML tool that prints an unencrypted Bitwarden/Vaultwarden JSON export as a categorized paper backup, or selected entries as cards (A4–A7, optionally as an A4 cut sheet). No network access, no dependencies. User interface in German. MIT licensed.

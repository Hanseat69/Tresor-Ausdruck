# Tresor-Ausdruck

**Deutsch** · [English](#english)

Druckt einen **Bitwarden- oder Vaultwarden-Tresor** als Papier-Sicherung aus: den ganzen Tresor nach Kategorien geordnet oder einzelne Einträge als kleine Karte.

Eine einzige HTML-Datei, die offline im Browser läuft. Keine Installation, kein Server, keine Abhängigkeiten. Oberfläche und Ausdruck auf Deutsch und Englisch.

![Oberfläche mit Vorschau](docs/interface-de.png)

## Funktionen

- **Kategorisierter Ausdruck** nach Ordnern oder Eintragstyp, mit Inhaltsverzeichnis und Kategorie-Symbolen
- **Alle Eintragstypen**: Anmeldungen, Zahlungskarten, Identitäten, sichere Notizen, SSH-Schlüssel, dazu eigene Felder, TOTP-Schlüssel, frühere Passwörter und Metadaten
- **Einzelne Einträge auswählen** mit Suche
- **Vor dem Druck bearbeiten**: Texte ändern, Websites ergänzen, einzelne Felder (z. B. TOTP-Schlüssel oder Notizen) vom Druck ausnehmen. Änderungen gelten nur für den Ausdruck.
- **Formate**: A4, A5, A6, A7, US Letter, Karteikarten 4×6″ und 3×5″, direkt oder als **Schneidebogen** mit Schnittlinien
- **Umfang „Kompakt“** für kleine Karten
- **Lesbare Passwörter**: Ziffern blau, Sonderzeichen rot, Leerzeichen als `␣`, Zeichenanzahl unter jedem Passwort
- **Warnung**, wenn ein Eintrag nicht auf seine Karte passt, statt ihn still abzuschneiden
- **Deutsch und Englisch**, automatisch nach Browsersprache, umschaltbar

![A4-Schneidebogen mit acht A7-Karten](docs/cut-sheet-a7.png)

## Benutzung

1. [`Tresor-Ausdruck.html`](Tresor-Ausdruck.html) herunterladen (Datei öffnen, dann „Download raw file“).
2. In Bitwarden oder Vaultwarden den Tresor exportieren, Format **„.json“** (nicht verschlüsselt).
3. `Tresor-Ausdruck.html` lokal im Browser öffnen (getestet mit Microsoft Edge) und die Exportdatei hineinziehen.
4. Auswahl und Format wählen, drucken.
5. Die Exportdatei danach löschen, auch aus Downloads und Papierkorb.

Zum Ausprobieren ohne eigene Daten: [`beispiel/beispiel-export.json`](beispiel/beispiel-export.json) mit erfundenen Einträgen.

Im Druckdialog: Skalierung **100 %**, **Kopf- und Fußzeilen aus**, **Hintergrundgrafiken an**. Mehr dazu in der Hilfe des Tools.

## Sicherheit

- Die Seite läuft vollständig lokal. Eine Content-Security-Policy sperrt alle Netzwerkzugriffe; die Seite kann technisch nichts nachladen oder senden.
- Die Daten liegen nur im Arbeitsspeicher und verschwinden beim Schließen der Seite.
- Keine externen Bibliotheken. Die Symbole sind direkt in der Datei eingebettet.
- **Nutze die Datei lokal**, nicht über eine fremde Webseite. Der gesamte Quelltext steht in der einen Datei und lässt sich vor der Nutzung prüfen.
- Ein Ausdruck aller Passwörter ist so wertvoll wie der Tresor selbst. Verwahre ihn entsprechend sicher.

Nicht gedruckt werden die privaten Schlüssel von Passkeys, da sie vom Papier nicht nutzbar sind.

## Übersetzen

Weitere Sprachen sind willkommen, am liebsten von Muttersprachlern:

1. In `Tresor-Ausdruck.html` im Block `const I18N` den Abschnitt `en` kopieren, als neuen Sprachcode einfügen (z. B. `fr`) und die Werte übersetzen. Die Schlüssel bleiben unverändert, Platzhalter wie `{n}` auch.
2. Die Sprache in `const LANGS` eintragen, z. B. `['fr', 'FR', 'Français']`.
3. Einen Hilfe-Block `<div class="help-body" data-help="fr">` ergänzen (Vorlage: der englische Block).
4. Optional Stichwörter für die Ordner-Symbole in `ICON_CATALOG` ergänzen.
5. Pull Request stellen.

Fehlt ein Text in einer Sprache, wird automatisch Englisch angezeigt.

## Fehler melden

Fehler und Ideen gern als [Issue](../../issues). Bitte den Text aus „Details kopieren“ mitschicken; er enthält Version, Sprache und Zeitpunkt, aber keine Tresordaten. **Niemals echte Exportdateien oder Passwörter in Issues hochladen.**

## Lizenz

[MIT](LICENSE) für den Code dieses Projekts. Die eingebetteten Symbole stammen von [Lucide](https://lucide.dev) (ISC-Lizenz, einige aus Feather unter MIT); die Lizenztexte stehen im Kopf von `Tresor-Ausdruck.html`.

Dieses Projekt ist nicht mit Bitwarden Inc. verbunden. Bitwarden ist eine Marke von Bitwarden Inc.

---

<a id="english"></a>

# Tresor-Ausdruck (English)

Prints a **Bitwarden or Vaultwarden vault** as a paper backup: the whole vault sorted by category, or selected entries as small cards.

A single HTML file that runs offline in your browser. No installation, no server, no dependencies. User interface and printout in English and German. *(“Tresor-Ausdruck” is German for “vault printout”.)*

![Interface with preview](docs/interface-en.png)

## Features

- **Categorized printout** by folder or entry type, with table of contents and category icons
- **All entry types**: logins, payment cards, identities, secure notes, SSH keys, plus custom fields, TOTP keys, previous passwords and metadata
- **Select single entries** with search
- **Edit before printing**: change text, add websites, leave single fields (e.g. TOTP key or notes) off the printout. Changes apply to the printout only.
- **Formats**: US Letter, 4×6″ and 3×5″ index cards, A4, A5, A6, A7, printed directly or as a **cut sheet** with cutting lines
- **“Compact” detail level** for small cards
- **Readable passwords**: digits in blue, symbols in red, spaces shown as `␣`, character count below each password
- **Warning** when an entry doesn’t fit on its card, instead of silently cutting it off
- **English and German**, chosen automatically from your browser language, switchable

![Letter cut sheet with four 3×5 cards](docs/cut-sheet-3x5.png)

## Usage

1. Download [`Tresor-Ausdruck.html`](Tresor-Ausdruck.html) (open the file, then “Download raw file”).
2. Export your vault from Bitwarden or Vaultwarden in **“.json”** format (unencrypted).
3. Open `Tresor-Ausdruck.html` locally in your browser (tested with Microsoft Edge) and drop the export file into it.
4. Choose entries and format, then print.
5. Delete the export file afterwards, including from Downloads and the recycle bin.

To try it without your own data, use [`beispiel/beispiel-export.json`](beispiel/beispiel-export.json) with made-up entries.

In the print dialog: scale **100%**, **headers and footers off**, **background graphics on**. See the built-in help for details.

## Security

- The page runs entirely locally. A Content Security Policy blocks all network access; the page technically cannot load or send anything.
- Your data stays in memory only and is gone when you close the page.
- No external libraries. Icons are embedded in the file.
- **Use the file locally**, not from someone else’s website. All source code is in that one file and can be reviewed before use.
- A printout of all your passwords is as valuable as the vault itself. Store it accordingly.

Private keys of passkeys are not printed, as they can’t be used from paper.

## Translating

More languages are welcome, ideally from native speakers. See [Übersetzen](#übersetzen) above. In short: copy the `en` block in `const I18N`, translate the values, add the language to `const LANGS`, add a help block `<div class="help-body" data-help="xx">`, and open a pull request. Missing strings fall back to English.

## Reporting issues

Bugs and ideas are welcome as [issues](../../issues). Please include the text from “Copy details”; it contains version, language and time, but no vault data. **Never upload real export files or passwords to issues.**

## License

[MIT](LICENSE) for this project’s code. Embedded icons by [Lucide](https://lucide.dev) (ISC license, some derived from Feather under MIT); license texts are in the header of `Tresor-Ausdruck.html`.

This project is not affiliated with Bitwarden Inc. Bitwarden is a trademark of Bitwarden Inc.

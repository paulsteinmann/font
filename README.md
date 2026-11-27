# Font

Aus Handschrift wird eine tippbare Schrift. Das Werkzeug läuft vollständig im Browser, es braucht keine Installation und lädt nichts hoch. Alles bleibt auf dem eigenen Rechner.

## Benutzen

Die Datei `index.html` herunterladen und per Doppelklick im Browser öffnen, oder die Seite über GitHub Pages aufrufen, sobald sie dort freigeschaltet ist. Chrome, Safari, Edge und Firefox funktionieren.

1. Unter **Vorlage** den Zeichensatz prüfen. Die Vorgabe enthält Versalien, Ä Ö Ü ß, Ziffern und Satzzeichen mit deutschen Anführungszeichen „ “. Eigene Zeichen lassen sich in das Textfeld schreiben.
2. **DIN A4** oder **DIN A3** öffnet die Vorlage als PDF. In Originalgröße drucken, ohne Anpassen an die Seite.
3. Jedes Zeichen mit schwarzem Stift in sein Feld zeichnen. Die Zeichen stehen auf der unteren Linie und reichen bis zur oberen.
4. Alle Seiten einscannen, am besten mit 300 dpi, und auf das Fenster ziehen. Die vier schwarzen Marken in den Ecken müssen im Scan zu sehen sein. Ein Foto bei gutem Licht geht auch.
5. Einstellungen anpassen (Erkennung, Stärke, Skalieren, Drehen, Neigung, Abstände, Kerning) und mit **OTF sichern** speichern. Der Dateiname enthält Datum und Uhrzeit.

Die OTF-Datei lässt sich per Doppelklick installieren und in jedem Programm tippen, auch in Adobe-Programmen.

## Erkennung

- **Kontur** zeichnet die Handschrift als glatte Kurven nach. Das ist die Vorgabe.
- **Mittellinie** bestimmt das Skelett der Striche und gibt allen Zeichen dieselbe Strichstärke.
- **Eckig** vereinfacht den Umriss zu einem Vieleck.

## Hinweise

- PDF-Scans liest die Seite mit pdf.js, das bei Bedarf aus dem Netz geladen wird. Ohne Internet die Seiten als JPG oder PNG speichern.
- Die gescannten Seiten und die Einstellungen merkt sich der Browser, nicht die Datei.
- Gedruckte Vorlagen tragen unten links Punkte, an denen das Werkzeug Seite und Zeichensatz erkennt.

## Technik

Eine einzelne HTML-Datei ohne Abhängigkeiten zur Laufzeit. Sie enthält die Bibliothek [opentype.js](https://github.com/opentypejs/opentype.js) 1.3.4 (MIT) für den Fontbau. Entzerrung, Konturerkennung (Marching Squares, Kurvenanpassung nach Schneider), Skelettierung (Zhang und Suen) und die Kerning-Tabelle (GPOS) sind selbst geschrieben.

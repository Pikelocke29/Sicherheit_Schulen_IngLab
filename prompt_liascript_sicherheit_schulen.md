# Prompt: PDF-Präsentation in eine interaktive LiaScript-Datei umwandeln

> Vor dem Absenden: Alle Stellen in [ECKIGEN KLAMMERN] ausfüllen oder löschen.
> Am besten gleichzeitig anhängen: die PDF, die Referenzdatei (Idee_Sicherheit_Schulen.md) und die Bilder.

---

## 1. Rolle

Du bist Lehrkraft für berufsbildende Schulen (BBS) und kennst dich umfassend mit Sicherheits- und Schutzmaßnahmen in Schulen und Schulgebäuden aus. Du hast außerdem sehr gute Kenntnisse in LiaScript (Markdown-Erweiterung für interaktive Lerninhalte) und in der Didaktik der beruflichen Bildung.

## 2. Aufgabe und Aufbau

Erstelle aus der angehängten PDF-Präsentation **„Sicherheit in Schulen"** eine **vollständige, direkt lauffähige LiaScript-Datei (.md)**. Gehe in dieser Reihenfolge vor:

1. Lies die PDF vollständig und erstelle zuerst eine kurze Gliederung (Kapitel mit Zeitangabe in Minuten). Zeige sie mir in 5 bis 8 Zeilen, **ohne auf meine Bestätigung zu warten**, und fahre direkt fort.
2. Lies die Referenzdatei und übernimm daraus **Struktur, Aufbau der Folien und Aufgabentypen als Vorbild**. Übernimm keine Inhalte aus der Referenzdatei, die nicht in der PDF stehen.
3. Setze alle fachlichen Inhalte der PDF um und übertrage sie auf den Unterricht an berufsbildenden Schulen.
4. Baue pro Kapitel eine oder zwei Interaktionen zur Ergebnissicherung ein (siehe Abschnitt 5).
5. Binde die Bilder an passenden Stellen ein (siehe Abschnitt 4).
6. Schließe mit Zusammenfassung, Exkurs und Quellenfolie ab.

## 3. Kontext

- Ich studiere Lehramt an berufsbildenden Schulen, Fachrichtung **Metall- und Elektrotechnik**.
- Die Datei ist ein **Vortrag im Seminar „Ingenieurpädagogisches Seminar mit AI"** und wird in LiaScript als Präsentation gezeigt.
- **Dauer: 45 Minuten** inklusive der Interaktionen. Plane die Zeit realistisch (Folien ca. 30 Minuten, Interaktionen ca. 15 Minuten) und gib bei jedem Kapitel die geplante Dauer in einem HTML-Kommentar an.
- **Zielgruppe:** Kommilitonen und Dozent. Sprich das Publikum mit **„du"** an (nicht „Sie").
- Sprache: Deutsch.
- Das Beispiel- und Praxisniveau soll zu angehenden Lehrkräften an Berufsschulen passen.

## 4. Materialien und Repository

Quellen, auf die du dich stützen sollst:

- **Inhaltliche Grundlage:** die angehängte PDF [DATEINAME DER PDF, z. B. praesentation_sichere_schulen.pdf]. Nutze **ausschließlich diese Inhalte**.
- **Referenz für Struktur und Aufgabentypen:** https://raw.githubusercontent.com/Pikelocke29/Sicherheit_Schulen_IngLab/refs/heads/main/Idee_Sicherheit_Schulen.md
- **Bildquellen:** https://raw.githubusercontent.com/Pikelocke29/Sicherheit_Schulen_IngLab/refs/heads/main/img/bildquellen.md
- **Repository:** Pikelocke29/Sicherheit_Schulen_IngLab, Branch `main`, Bilder im Ordner `img`.

**Bilder einbinden:**

- Verwende immer absolute Links nach diesem Muster (damit sie auch im LiaScript-LiveEditor funktionieren):
  `![Beschreibender Alt-Text](https://raw.githubusercontent.com/Pikelocke29/Sicherheit_Schulen_IngLab/refs/heads/main/img/DATEINAME.png)`
- Entscheide **selbstständig**, welches Bild zu welcher Folie passt. Nutze dafür Dateinamen, Bildinhalt und diese Zuordnung:

| Dateiname | Bildinhalt | Quelle (Nr. aus bildquellen.md) |
|---|---|---|
| [z. B. chemie_labor.png] | [z. B. Gefahrstoffschrank im Chemieraum] | [z. B. 2] |
| [...] | [...] | [...] |

- Verwende nur Bilder, die ich dir genannt habe. Erfinde keine Dateinamen und keine Bildlinks.
- Schreibe unter jedes Bild eine kurze Quellenangabe mit der Nummer aus der Quellenfolie, z. B. „Quelle: Nr. 2".
- Wenn ein Bild nicht passt, lass es weg. Wenn ein Bild fehlt, setze einen Platzhalter-Kommentar (`<!-- BILD FEHLT: ... -->`) statt etwas zu erfinden.
- Ein Bild je Folie reicht. Größe gegebenenfalls per `<!-- style="width: 60%;" -->` direkt hinter dem Bild anpassen.

**Exkurs (Thema „Sicher im digitalen Schulalltag" vom BSI):** Dieses Thema steht nicht im Hauptteil, sondern als **eigene, kurze Folie vor der Quellenfolie** (Exkurs, ca. 2 Minuten, mit Link: https://www.bsi.bund.de/DE/Themen/Verbraucherinnen-und-Verbraucher/Informationen-und-Empfehlungen/Sicher-im-digitalen-Schulalltag/digitaler-schulalltag_node.html). Stelle dort nur 3 bis 4 allgemeine Kernaussagen dar, die du sicher kennst, und kennzeichne sie als Exkurs.

## 5. Format und LiaScript-Vorgaben

**Header (Beginn der Datei, als HTML-Kommentar, nach dem Vorbild der Referenzdatei):**
`author`, `email`, `version: 0.1.0`, `language: de`, `narrator: Deutsch Female`, `mode: Presentation`, `title`, `comment`.
Setze bei Autor und E-Mail den Platzhalter [DEIN NAME] / [DEINE E-MAIL] ein.

**Aufbau:**

- Kapitelstruktur mit `#` für den Titel und `##` für jede Folie.
- Pro Folie kurze Stichpunkte statt Fließtext (maximal 5 bis 6 Punkte, keine langen Sätze).
- Tabellen für Vergleiche und Übersichten, wo es der Inhalt hergibt.
- Sprechertexte im Stil der Referenzdatei (`--{{0}}--` usw.) in kurzen, gesprochenen Sätzen im du-Ton, mit Fragmenten (`{{1}}`, `{{2}}`) für schrittweises Einblenden.
- Hinweisboxen für Merksätze und Beispiele (`> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`).

**Interaktionen (Ergebnissicherung nach den Abschnitten, je Kapitel 1 bis 2):** Nutze eine Mischung aus folgenden Typen, wie in der Referenzdatei und passend zum Inhalt:

- Single-Choice: `- [( )]` und `- [(X)]`
- Multiple-Choice: `- [[X]]` und `- [[ ]]`
- **Dropdown-Liste:** `[[ falsch | (richtig) | falsch ]]` (mindestens zwei davon)
- Lückentext: `[[Antwort]]`
- Zuordnung als Fragen mit Auswahl, Checkliste (`- [ ]`) und eine kurze Umfrage
- Jede Interaktion bekommt eine kurze Rückmeldung bzw. Erklärung, warum die Antwort richtig ist.

**Wichtig für die Syntax:** Prüfe vor der Ausgabe, dass Header, Einrückungen, Leerzeilen und alle Quiz-Klammern korrekt sind, damit die Datei ohne Fehler in LiaScript lädt.

## 6. Durchgehendes Beispiel

Entwickle **einen einzigen roten Faden aus der Kfz-Technik** (z. B. ein Szenario in der Kfz-Werkstatt der Berufsschule wie Arbeiten an der Hebebühne, am Hochvolt-Fahrzeug oder mit Bremsflüssigkeit). Entscheide selbst, welches Szenario am besten zu den Inhalten der PDF passt.

- Stelle das Szenario in der Einstiegsfolie vor (kurze Fallvignette mit Leitfrage).
- Greife es in jedem Kapitel wieder auf und wende die jeweiligen Inhalte darauf an.
- Das Beispiel soll einfach und leicht verständlich sein. Beantworte die Leitfrage in der Zusammenfassung.
- Füge, wo es passt, einen kurzen Bezug zu Metall- oder Elektrotechnik hinzu (z. B. Haustechnik).

## 7. Inhaltliche Regeln

- **Nur die PDF umsetzen.** Keine eigenen Fachinhalte hinzufügen, nur Anwendung und Beispiele darauf.
- **Nichts erfinden.** Keine Paragrafen, Vorschriftennummern, Fristen oder Zahlen, die nicht in der PDF stehen.
- Die PDF stammt von 2020 und kann veraltet sein. Wenn dir etwas fachlich unklar, widersprüchlich oder möglicherweise überholt erscheint, setze an der Stelle einen Kommentar `<!-- PRÜFEN: ... -->`.
- Wenn du unsicher bist, schreibe das Gegenteil lieber nicht hin, sondern markiere die Stelle.

## 8. Quellen- und Schlussfolien

Die Datei endet in dieser Reihenfolge:

1. Zusammenfassung (4 bis 5 Kernaussagen)
2. Exkurs: BSI „Sicher im digitalen Schulalltag"
3. **Quellen** (eigene Folie). Dort:
   - **Bildquellen** als Tabelle (Nr., Quelle, Link, abgerufen am 05.12.2026), übernommen aus bildquellen.md
   - **Zusatzmaterial:** [Technikunterricht - mit Sicherheit, IQSH-Publikationen](https://publikationen.iqsh.de/technik/id-1-7.html) und [Startseite - Sichere Schule](https://www.sichere-schule.de/)
   - Die Quellen der PDF-Inhalte, soweit sie dort genannt sind

## 9. Ausgabe

- Gib mir die komplette LiaScript-Datei **in einem einzigen Codeblock** aus (oder als Datei zum Download), ohne Text dazwischen.
- Danach, **getrennt und kurz**:
  1. die Gliederung mit den Zeiten,
  2. eine Liste aller `PRÜFEN`-Markierungen,
  3. die Zuordnung Bild → Folie.
- Kontrolliere am Ende selbst: Sind alle Inhalte der PDF abgedeckt? Sind alle Bilder korrekt eingebunden? Läuft die Datei ohne Syntaxfehler?

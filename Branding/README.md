# JanGadget

**Coole Gadgets und mehr!** — JanGadget ist Jans Marke für Gadgets, Bastelprojekte und Tech-Spielereien. Das Gesicht der Marke ist ein freundlicher Roboterkopf mit Headset und Antenne: technisch, aber nahbar.

## Inhaltliche Grundlagen

- **Ton:** locker, neugierig, direkt. Du-Form. Begeisterung ja, Marketing-Floskeln nein.
- **Sprache:** Deutsch für Inhalte; die Tagline bleibt immer „Coole Gadgets und mehr!“.
- **Schreibweise:** im Fließtext „JanGadget“ (ein Wort, J und G groß). In Versalien („JANGADGET“) nur als Wortmarke oder Display-Titel.
- Beispiel Überschrift: „Neue Gadgets im Test“ · Beispiel Button: „Mehr ansehen“.

## Logo

Das Logo besteht aus der **Bildmarke** (Roboterkopf) und der **Wortmarke** „JANGADGET“, darunter die Tagline. Alle Varianten liegen unter *Assets → Logos* (Hinweise dort).

- **Komplettlogo** (`jangadget-logo-full`) – Standard für Startseiten, Titel, Präsentationen.
- **Bildmarke** (`jangadget-mark`) – Avatare, Favicons, App-Icons, kleine Flächen.
- **Wortmarke** (`jangadget-wordmark`) – Header und Leisten mit wenig Höhe.
- Jede Variante gibt es als **Normal** (Navy + Blau, für hellen Grund) und **Invers** (Weiß + Blau, für dunklen Grund oder `brand-navy`).
- **Schutzzone:** rundum mindestens die Höhe eines Wortmarken-Buchstabens freihalten; im großen Format `space-16`.
- **Nicht:** Farben ändern, verzerren, Schatten oder Verläufe hinzufügen, das Normal-Logo auf dunklen Grund setzen, die Tagline umformulieren.

## Visuelle Grundlagen

**Farbe.** Zwei Markenfarben direkt aus dem Logo: `brand-navy` (#00497F) trägt die Fläche, `brand-blue` (#028AFF) setzt die Akzente – wie die leuchtenden Augen auf dem Navy-Kopf. Regel: viel Navy oder Weiß, wenig Blau.
- Primäre Aktionen nutzen `primary` (hell Navy, dunkel Blau) mit `on-primary`.
- `brand-blue` nie als Fließtextfarbe auf hellem Grund (nur ca. 3,4:1); für Icons, Linien und Schrift ab 24px ok.
- `tint` als ruhige Markenfläche; `success`/`danger` nur für Zustände.

**Typografie.** `display` (Orbitron) für Titel in Versalien – technisch und eckig-rund wie die Wortmarke; `sans` (Inter) für alles andere. Die Tagline-Optik (fett, Versalien, Laufweite 0,3em) gibt es als Stil `tagline`. Beide Schriften kommen von Google Fonts:
`https://fonts.googleapis.com/css2?family=Orbitron:wght@500;600;700&family=Inter:wght@400;600;700&display=swap`

**Form.** Runde Formen aus dem Roboterkopf (`radius-pill` für Avatare und Pills), weiche Ecken aus der Wortmarke (`radius-sm`, `radius-md`), Karten mit `radius-lg`. Flach mit Haarlinien (`border`); `shadow-card` nur für schwebende Elemente.

**Raster.** 4px-Basis: `space-1` … `space-16`.

## Ikonografie

Noch kein eigenes Icon-Set. Bis dahin: Linien-Icons mit 2px Strich und runden Enden, in `ink` oder `brand-blue`. Keine Emojis als Icons.

## Web-Footer

Jede JanGadget-Projektseite endet mit der Footer-Zeile (Englisch, dezent in `small` und `ink-muted`):
`Made by JanGadget` – läuft die Seite unter einer Open-Domains-Subdomain, davor `Free domain by <a href="https://open-domains.net/">Open Domains</a> · `.

---

© 2026 Jan / JanGadget – alle Rechte vorbehalten. Nutzung nur mit schriftlicher Genehmigung, siehe [LICENSE](../LICENSE).

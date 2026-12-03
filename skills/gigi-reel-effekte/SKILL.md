---
name: gigi-reel-effekte
description: >-
  Reel-Template und Effekt-System für Gigi and the Beauties, extrahiert aus dem
  viralen "17 video effects"-Reel von tenfoldmarc. Nutze diesen Skill, wenn ein
  Gigi-Reel im Listicle-/Katalog-Stil gebaut werden soll (durchgehender
  Talking-Head mit stehendem Header, nummerierten Items, großem Akzent-Label,
  Keyword-Captions und Comment-to-DM-CTA) oder wenn benannte Video-Effekte auf
  Gigis eigenes Footage gelegt werden sollen.
---

# Gigi Reel-Effekte

Das wiederverwendbare Reel-System, das aus dem Referenz-Reel
**„17 video effects claude can create"** (Creator: *tenfoldmarc* / Marc Cleroux)
herausgezogen wurde — übersetzt auf **Gigi and the Beauties**.

> Begleitdateien:
> - `referenz-analyse.md` – Shot-für-Shot-Zerlegung des Originals
> - `effekt-katalog.md` – alle 17 Effekte + wie reproduzierbar
> - `referenz/` – Standbilder aus dem Original als visuelle Vorlage

---

## Wofür dieser Skill da ist

1. **Template anwenden:** Aus einem einzelnen Talking-Head-Take von Gigi ein
   dichtes Listicle-Reel bauen (z. B. „12 Beauty-Hacks, die jeder kennen sollte").
2. **Effekte legen:** Einen oder mehrere der benannten Effekte aus dem Katalog
   auf Gigis Footage anwenden.
3. **Markenkonsistenz:** Jedes Reel benutzt dieselbe Overlay-Sprache, damit der
   Feed wie aus einem Guss wirkt.

---

## Die 9 Kern-„Skills" (die eigentliche Formel)

Das ist der übertragbare Teil — unabhängig vom Thema:

1. **Stehender Header oben links.** Zwei Zeilen: Titelzeile (dick, Akzentfarbe,
   schmal laufend) + Unterzeile (weiß). Bleibt das **ganze Video** stehen →
   sofortiger Kontext für Neuzuschauer + Wiedererkennung im Feed.
2. **Counter mittig** (`01/12`, `02/12` …). Signalisiert eine vollständige Liste
   und erzeugt einen *Open Loop* — man will wissen, was Nr. 12 ist → Retention.
3. **Großes Item-Label in Akzentfarbe**, dicke Display-Schrift, zentriert unten.
   Das ist der „Beat" jedes Abschnitts.
4. **Ein einziger durchgehender Take.** Alle Items/Effekte werden LIVE über
   denselben Shot gelegt. Zeigt Bandbreite **ohne** Szenenwechsel → billig zu
   drehen, wirkt trotzdem reich.
5. **Keyword-Captions unten.** Dick, weiß, die *wichtigen Wörter* in Akzentfarbe
   hervorgehoben (im Original: „100% for you", „follow", „like this").
6. **Hohe Taktung.** Im Mittelteil ~1 Item pro Sekunde. Dichte = Retention.
7. **Comment-to-DM-CTA.** „Kommentiere **[KEYWORD]**, dann schick ich dir …" →
   triggert DM-Autoresponder → Reichweite + Leads. Dazu „folge für mehr".
8. **Social Proof am Ende.** Profilkarte / Zahlen einblenden.
9. **Hook = Zahl + Versprechen.** Titel nennt eine konkrete Zahl und einen
   Payoff. Am Ende ein größeres Versprechen als Cliffhanger („demnächst 26 …").

---

## Marken-Kit (ANPASSEN — Platzhalter)

> ⚠️ Diese Werte sind noch Platzhalter aus dem Original. Vor dem ersten echten
> Gigi-Reel mit den tatsächlichen Marken-Werten ersetzen (siehe „Offene Punkte").

| Element        | Original (tenfoldmarc) | Gigi (Platzhalter – bitte bestätigen) |
|----------------|------------------------|----------------------------------------|
| Akzentfarbe    | Gelb/Gold `#F2D024`    | `#______` (Gigi-Brandfarbe)            |
| Textfarbe      | Weiß `#FFFFFF`         | Weiß                                   |
| Titel-Font     | Dicke, schmale Grotesk | `________` (Gigi-Headline-Font)        |
| Caption-Font   | Dicke Grotesk          | `________`                             |
| Grundstimmung  | warm, dunkel, Innenraum| `________`                             |

---

## Ablauf: ein Gigi-Reel in diesem Stil bauen

1. **Footage prüfen:** Einen stabilen, durchgehenden Talking-Head-Take von Gigi
   (vertikal 1080×1920 bevorzugt). Länge 20–35 Sek.
2. **Skript in Items gliedern:** Hook (0–3 s) → N nummerierte Items → CTA.
   Pro Item 1 kurzer Satz; Keyword fürs Caption-Highlight markieren.
3. **Overlays bauen:** Header + Counter + Label + Captions als transparente PNGs
   oder direkt per `ffmpeg drawtext` / `overlay`. Siehe `effekt-katalog.md` für
   die ffmpeg-Rezepte pro Effekt.
4. **Effekte zuordnen:** Nicht jedes Item braucht einen fancy Effekt — die
   meisten tragen nur Text. 2–4 „Showcase"-Effekte reichen (z. B. digital zoom,
   cover story, headline wall).
5. **CTA + Social Proof** ans Ende.
6. **Export:** H.264, 1080×1920, 30 fps, AAC-Audio. Im Scratchpad rendern, dem
   User per `SendUserFile` schicken.

---

## Machbarkeit in dieser Umgebung (ehrlich)

In diesem Cloud-Container ist **`ffmpeg` da**, kein After Effects, kein
AI-Video-Tool. Darum:

- **Zuverlässig reproduzierbar (reine Overlays/Text/Zoom):** Header, Counter,
  Labels, Keyword-Captions, digital zoom, zoom-through cut, headline wall,
  checklist, cover story, chart grow, phone mockup, ui world, frame break.
- **Mit Vorbedingung:** green screen (nur wenn Gigi vor echtem Greenscreen
  dreht → Chroma-Key), couch wall / pull-back reveal (brauchen Composite-Arbeit).
- **Nur als Näherung / nicht sauber in ffmpeg:** orbit, vertigo, doodle boil,
  digital 3D-Kamerafahrten — die bräuchten AE o. ä. Ehrlich kommunizieren.

Details + Befehle: `effekt-katalog.md`.

---

## Offene Punkte (vom User gebraucht)

- [ ] Gigis echte **Marken-Akzentfarbe** (Hex) und **Headline-Font**.
- [ ] 1–3 **eigene Videos** von Gigi zum Anwenden (hat der User angekündigt).
- [ ] Gewünschtes **Thema/Skript** fürs erste Reel (z. B. „X Beauty-Hacks …").
- [ ] **CTA-Keyword** für den DM-Trigger (Original war „STUDIO").

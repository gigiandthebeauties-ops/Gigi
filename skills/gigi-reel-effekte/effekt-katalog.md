# Effekt-Katalog (17 Effekte) + Reproduktion

Jeder Effekt aus dem Referenz-Reel: was er ist, wie man ihn auf Gigis Footage
nachbaut, und wie realistisch das **in dieser Umgebung** (nur `ffmpeg`, kein
After Effects / AI-Video) ist.

Legende Machbarkeit:
- 🟢 **sauber in ffmpeg** reproduzierbar
- 🟡 **mit Vorbedingung / Composite-Aufwand**
- 🔴 **nur Näherung** (eigentlich AE/AI-Tool nötig) — ehrlich ansagen

---

### 01 · orbit 🔴
Kleine Clip-/Foto-Thumbnails kreisen um die Person.
*ffmpeg:* nur als grobe Näherung (bewegte Overlays auf Kreisbahn via
`overlay` + Sinus/Kosinus-Expressions pro Thumbnail). Echte 3D-Tiefe fehlt.
*Gigi-Idee:* Produkt-/Vorher-Nachher-Thumbnails um Gigi kreisen lassen.

### 02 · couch wall 🟡
Wand aus vielen kleinen Videos hinter der Person.
*Voraussetzung:* Person muss freigestellt werden (Greenscreen oder Roto).
Danach Grid aus Clips als Hintergrund, Person davor. *ffmpeg:* Grid baubar
(`xstack`), Freistellen ohne Greenscreen = 🔴.

### 03 · ui world 🟢
Eine schwebende App-/Prompt-Box im Raum (hier Claude-Eingabe).
*ffmpeg:* PNG-Mockup der Box mit leichter Perspektive (`perspective`/`rotate`)
als Overlay einblenden, dezent scalen/faden. Sehr gut machbar.
*Gigi-Idee:* schwebende „Beauty-Routine"-Karte / DM-Mockup.

### 04 · frame break 🟢
Person sitzt in einem Rahmen und „bricht" heraus.
*ffmpeg:* Rahmen-PNG über verkleinertem Video; für den „Ausbruch" zweite Ebene
(Kopf/Arm freigestellt) über den Rahmenrand. Grundversion 🟢, Ausbruch 🟡.

### 05 · digital zoom 🟢
Harter digitaler Push-In.
*ffmpeg:* `scale` + `crop` mit animiertem Zoom (`zoompan`) oder keyframed
`crop`. Sehr gut, oft genutzter „Beat"-Effekt.

### 06 · phone mockup 🟢
Smartphone-Mockup mit App daneben.
*ffmpeg:* Phone-Frame-PNG + Screen-Recording/Bild hineincomposen (`overlay`),
leicht geneigt. Gut machbar.

### 07 · checklist 🟢
Animierte To-do-/Haken-Liste.
*ffmpeg:* Liste als Text (`drawtext`), Haken nacheinander per `enable='between(t,..)'`
einblenden. Gut machbar. *Gigi-Idee:* „Skincare-Steps" abhaken.

### 08 · headline wall 🟢
Collage aus Schlagzeilen/Schnipseln.
*ffmpeg:* mehrere Text-/Bild-Schnipsel als Overlays gestaffelt einblenden.
Gut machbar. *Gigi-Idee:* Presse-/Testimonial-Schnipsel.

### 09 · zoom-through cut 🟢
Zoom „durch" die Person als Schnitt-Übergang.
*ffmpeg:* starker `zoompan` bis Weiß/Blur, dann Cut in nächsten Clip. Gut.

### 10 · chart grow 🟢
Wachsende Linien-/Balken-Chart.
*ffmpeg:* Chart als Bildsequenz (z. B. mit matplotlib/Python rendern) oder
animiertes PNG-Overlay, das reinwächst (`enable`/`overlay` mit Zeit). Gut.
*Gigi-Idee:* „so sind meine Hautwerte gestiegen".

### 11 · pull-back reveal 🟢
Kamera zieht raus → alles war ein App-Fenster / Bildschirm.
*ffmpeg:* Video in ein Fenster-PNG einbetten, dann per `zoompan` herauszoomen.
Gut machbar.

### 12 · green screen 🟡
Person vor austauschbarem Hintergrund.
*Voraussetzung:* vor echtem Greenscreen gedreht → `chromakey`/`colorkey` in
ffmpeg = sauber (🟢). Ohne Greenscreen = Roto nötig (🔴).

### 13 · paint / reveal („P A") 🟡
Farb-/Paint-Wipe, der den nächsten Look freilegt.
*ffmpeg:* animierte Masken-/Wipe-Transition (`xfade` mit custom Wipe oder
Alpha-Maske als Bildsequenz). Mittel.

### 14 · doodle boil 🔴
Handgezeichnete „kochende" Outline um die Silhouette (Frame-by-Frame-Wackeln).
*ffmpeg:* nicht sauber — braucht Roto-Silhouette + gezeichnetes Boil.
Näherung über Edge-Detect (`edgedetect`) + Jitter, sieht aber anders aus.

### 15 · vertigo 🔴
Dolly-Zoom (Hintergrund verzieht sich, Person bleibt gleich groß).
*ffmpeg:* nicht echt möglich (braucht Tiefen-/3D-Info). Grobe Näherung:
Hintergrund separat scalen — nur mit freigestellter Person.

### 16 · cover story 🟢
Person wird zum Magazin-Cover (Titel „STUDIO", Cover-Lines).
*ffmpeg:* Magazin-Typo als Overlay (`drawtext` mit Serifen-Font) über das
Standbild/Video, Rahmen + Masthead. Sehr effektvoll und gut machbar.
*Gigi-Idee:* „GIGI — The Beauty Issue".

### 17 · (letzter Effekt / Übergang in CTA) 🟢
Übergang in die End-Karte. Overlay-/Fade-basiert, gut machbar.

---

## Empfehlung für Gigi (Priorität)

Für ein erstes markanteres Reel reichen **diese 🟢-Effekte**, die zusammen
schon sehr „produziert" wirken:

1. **digital zoom** (05) — als Beat auf wichtige Sätze
2. **cover story** (16) — ein Wow-Moment
3. **headline wall** (08) oder **checklist** (07) — thematisch (Beauty-Steps)
4. **phone mockup** / **ui world** (06/03) — für die CTA/DM-Mechanik
5. **chart grow** (10) — falls ein „Ergebnis/Zahlen"-Moment vorkommt

Die 🔴-Effekte (orbit, vertigo, doodle boil) würde ich fürs Erste weglassen
oder nur als grobe Näherung anbieten — und das dem User klar sagen, statt so zu
tun, als käme es 1:1 wie im Original raus.

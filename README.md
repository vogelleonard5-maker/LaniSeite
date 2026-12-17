# LaniSeite

Persönliche Webseite von Lani: Berlin, Herthanerin, Liebe und Stadion. TikTok: [@lanibrauchtliebe](https://www.tiktok.com/@lanibrauchtliebe)

Die ganze Seite ist eine einzige Datei, `index.html`: HTML, CSS und JavaScript stehen inline, Schrift und Fotos sind eingebettet. Es gibt keine externen Skripte, Schriften, Cookies oder Tracker. Daneben liegen drei Begleitdateien, die mit auf den Server gehören: `teilen.jpg` (Vorschau beim Teilen), `icon-180.png` (Symbol auf dem Home-Bildschirm) und `mediakit.pdf`.

## Anschauen

`index.html` im Browser öffnen. Wie die Seite am Handy und am Desktop aussieht, zeigen die Bilder in `vorschau/` (zum Beispiel `v14-handy-komplett.jpg` für die ganze Seite am Handy, `v13-v14-vergleich-handy.jpg` für vorher und nachher).

## Aufbau

Einstieg mit Foto, Zahlen und Spruch, ein Laufband, dann drei Kapitel:

- **Wer ich bin:** Steckbrief, Über mich, Quiz. Danach Lanis Motto als Zitat.
- **Was ich mache:** Stadion mit den drei Eintrittskarten, Folge mir mit den Top 3, Hall of Fame.
- **Zusammenarbeit:** Kooperationen mit Mediakit und Kontakt. „Unterstützen“ erscheint hier erst, wenn ein Spendenlink eingetragen ist.

Alte Sprungmarken wie `#steckbrief`, `#quiz`, `#folge-mir` oder `#kontakt` funktionieren weiter.

## Online und QR-Code

Die Seite läuft über GitHub Pages unter **https://vogelleonard5-maker.github.io/LaniSeite/**. Alles, was auf `main` landet, ist kurz darauf dort online, auch die Dateien in `versionen/` und `vorschau/`.

Der QR-Code zu dieser Adresse liegt in `qr/`:

- `lani-qr.png`: 1960 × 1960 px, zum Drucken bis etwa 16 cm Kantenlänge (300 dpi)
- `lani-qr.svg`: Vektor, für Druckereien und jede Größe
- `lani-qr-karte.png`: Karte im Look der Seite, 1600 × 2000 px (Vorlage: `vorlagen/qr-karte.html`)

Gedruckt sollte der Code mindestens 3 × 3 cm groß sein, als Faustregel gilt Scanabstand geteilt durch 10. Er funktioniert, solange die Seite unter dieser Adresse erreichbar ist. Ändert sich die Adresse, braucht es einen neuen Code.

## Versionen

Jede Version ist ein eigener Commit, dessen Nachricht mit der Versionsnummer beginnt (`v1: …` bis `v14: …`), und liegt zusätzlich unverändert in `versionen/`. Was sich jeweils geändert hat, steht in [VERSIONEN.md](VERSIONEN.md).

## Ändern

- **Links, E-Mail, Follower-Zahl, Spenden:** ganz unten in `index.html` unter `EINSTELLUNGEN` (`var SEITE = { … }`). Die Seite verteilt alles selbst auf die Knöpfe. Die geschäftliche E-Mail kommt bei `mail` rein und erscheint dann unter Kontakt und im Impressum. Solange kein Spendenlink eingetragen ist, sind „Unterstützen“, das Herz im Einstieg und „Oder du gibst einen aus“ ausgeblendet.
- **TikTok-Zahlen:** stehen fest im HTML (29,1K Follower, 946,2K Likes, Stand 11.12.2026). Sie stehen nur im Einstieg (am Handy unter dem Foto, am Desktop auf der Fotokarte). Zum Ändern nach `29,1K` und `946,2K` suchen. Sobald es eine Quelle gibt, die `{"follower": …, "likes": …, "stand": "…"}` liefert, trägt man sie bei `followerQuelle` ein, dann aktualisieren sich alle Zahlen selbst.
- **Top 3:** `links.topclip` zeigt auf den Clip mit 658,5K Aufrufen, `links.clip2` und `links.clip3` sind Platz 2 (192,7K) und 3 (144,8K). Leere Links führen zum TikTok-Profil. Vorschaubilder der Clips (Hochformat 3:4, z. B. `clip1.jpg`) neben `index.html` legen und bei `clipBilder` eintragen. Solange sie fehlen, zeigen die Cover das Foto vom Einstieg in drei Looks, jeweils mit einem Spruch (im HTML bei `class="clip__spruch"`).
- **WhatsApp:** Der Knopf „Nachricht“ und die Leiste unten zeigen absichtlich den Witz „Ja, denkste.“ (`links.whatsapp: "#denkste"`). Für den WhatsApp-Kanal den Link bei `links.whatsappKanal` eintragen, dann öffnen die WhatsApp-Kachel bei Folge mir und das WhatsApp-Symbol oben den Kanal.
- **Quiz:** Fragen und Lanis Reaktionen im Skript unter `var QUIZ`, die Sprüche fürs Ergebnis darunter in `QUIZ_URTEIL`.
- **Hall of Fame:** die drei Platzhalter im Abschnitt `id="kommis"` durch echte Kommentare ersetzen, ohne Namen und Profilbilder.
- **Teilen und Mediakit:** Nach dem Hochladen oben im `<head>` bei `og:image` die volle Adresse eintragen (z. B. `https://deine-seite.de/teilen.jpg`) und `og:url` ergänzen. Die Vorlagen liegen in `vorlagen/`: `teilen.html` und `icon.html` im Browser öffnen und als Bild speichern, `mediakit.html` öffnen, Platzhalter ersetzen und über Drucken → „Als PDF speichern“ (A4, ohne Ränder, Hintergrundgrafiken an) als `mediakit.pdf` sichern.
- **Impressum und Datenschutz:** Entwürfe zum Aufklappen in der Fußzeile. Vor dem Start ausfüllen (Geschäftsadresse statt Wohnadresse, Hoster) und prüfen lassen.
- **Easter Egg:** fünfmal schnell auf den runden Stempel am Foto tippen.
- **Farben:** seit v14 „Dämmerung“: Violett, Rosé, Lavendel, nach unten Nachtblau. Die Werte stehen oben im Stil unter `:root`, der Verlauf und die Farbwolken im Block „v14: Dämmerung“. Hertha-Blau `#004D9E` gibt es nur noch auf den Eintrittskarten, im Schottenkaro und bei den Platz-Nummern der Top 3. Zurück zu Blau-Weiß: `versionen/v13.html` als `index.html` nehmen.
- **Foto:** die Originale liegen in `bilder/`. Die Anleitung steht als Kommentar am Anfang von `<body>`.
- **Platzhalter** stehen in eckigen Klammern und sind gestrichelt markiert.
- **Privatsphäre:** Auf der Seite steht bewusst nur der Vorname. Keine Wohnadresse, Nummer, Geburtsdatum, Schule oder Arbeit, kein Block oder Sitzplatz und keine Termine kommender Spiele und Fahrten. Fürs Impressum eine Geschäftsadresse statt der Wohnadresse nutzen. Mehr dazu in der Anleitung am Anfang von `<body>`.

# LaniSeite

Persönliche Webseite von Lani: Berlin, Herthanerin, Liebe und Stadion. TikTok: [@lanibrauchtliebe](https://www.tiktok.com/@lanibrauchtliebe)

Die ganze Seite ist eine einzige Datei, `index.html`: HTML, CSS und JavaScript stehen inline, Schrift und Fotos sind eingebettet. Es gibt keine externen Skripte, Schriften oder Tracker.

## Anschauen

`index.html` im Browser öffnen. Wie die Seite am Handy und am Desktop aussieht, zeigen die Bilder in `vorschau/` (zum Beispiel `v9-handy-komplett.jpg` für die ganze Seite am Handy, `v10-handy.png` für den Einstieg).

## Versionen

Jede Version ist ein eigener Commit, dessen Nachricht mit der Versionsnummer beginnt (`v1: …` bis `v10: …`), und liegt zusätzlich unverändert in `versionen/`. Was sich jeweils geändert hat, steht in [VERSIONEN.md](VERSIONEN.md).

## Ändern

- **Links, Follower-Zahl, Spenden:** ganz unten in `index.html` unter `EINSTELLUNGEN` (`var SEITE = { … }`). Die Seite verteilt die Links selbst auf alle Knöpfe.
- **TikTok-Zahlen:** stehen fest im HTML (29,1K Follower, 946,2K Likes, Stand 11.12.2026). Zum Ändern nach `29,1K`, `946,2K` und `11.12.2026` suchen. Sobald es eine Quelle gibt, die `{"follower": …, "likes": …, "stand": "…"}` liefert, trägt man sie bei `followerQuelle` ein, dann aktualisieren sich alle Zahlen selbst.
- **Top-Clip:** `links.topclip` zeigt auf den Clip mit 658,5K Aufrufen. Für einen neuen Top-Clip dort den Link tauschen und nach `658,5K` suchen. Leer führen alle Top-Clip-Links zum TikTok-Profil.
- **WhatsApp:** zeigt absichtlich den Witz „Ja, denkste.“ (`links.whatsapp: "#denkste"`). Für einen echten Kanal oder Chat dort den Link eintragen.
- **Farben:** oben im Stil unter `:root` (Hertha-Blau `#004D9E`, Weiß, Hellblau, Nachtblau).
- **Foto:** die Originale liegen in `bilder/`. Die Anleitung steht als Kommentar am Anfang von `<body>`.
- **Platzhalter** stehen in eckigen Klammern und sind gestrichelt markiert.
- **Privatsphäre:** Auf der Seite steht bewusst nur der Vorname. Keine Wohnadresse, Nummer, Geburtsdatum, Schule oder Arbeit, kein Block oder Sitzplatz und keine Termine kommender Spiele und Fahrten. Fürs Impressum eine Geschäftsadresse statt der Wohnadresse nutzen. Mehr dazu in der Anleitung am Anfang von `<body>`.

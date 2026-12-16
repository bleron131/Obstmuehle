# Kunden-Website

Dieses Projekt ist die Website für einen externen Kunden, nicht für BMWeb selbst.

## Bevor du etwas baust

Wenn noch kein Abschnitt „Kunde“ unten ausgefüllt ist, frag zuerst nach:
- Name des Kunden bzw. der Firma
- Was das Unternehmen macht und wer die Zielgruppe ist
- Welche Seiten die Website braucht (z. B. Start, Leistungen, Über uns, Kontakt)
- Vorhandenes Logo, Farben oder Schriften
- Sprache(n) der Website

Trag die Antworten dann unten unter „Kunde“ ein, damit spätere Chats sie kennen.

## Werkzeuge

- **UI/UX Pro Max** (Skill in `.claude/skills/ui-ux-pro-max`): für Design-Entscheidungen
  wie Farben, Schriften, Layout und Barrierefreiheit verwenden.
- **21st** (MCP-Server in `.mcp.json`): für fertige UI-Bausteine verwenden.
  Der API-Schlüssel wird von der Cloud-Umgebung **BMWeb** mitgeschickt,
  er gehört nie in dieses Repository.
- **find-skills** (Skill in `.claude/skills/find-skills`): **immer zuerst verwenden**, bevor
  du eine neue Aufgabe angehst (z. B. „wie mache ich X“, neue Funktion, neues Werkzeug,
  Deployment, Tests, SEO, Formulare). Prüfe damit, ob es einen passenden, gut bewerteten
  Skill gibt, und schlag ihn dem Nutzer vor, statt alles von Grund auf selbst zu bauen.

## E-Mail an Betriebe

Für Anfragen an Betriebe immer `vorlage-email.md` verwenden und nur wenig anpassen.
Nie anbieten, persönlich vorbeizukommen.
Mails an Betriebe nur senden, wenn der Nutzer es ausdrücklich sagt. Sonst nur Entwürfe in Outlook anlegen, der Nutzer sendet oft selbst.

## Kunde

- **Name:** Restaurant Obstmühle, Pia Gwerder und Urs Mörgeli (bisherige Website: https://www.obstmuehle.ch, Stand © 2016). Nicht im Handelsregister (Zefix leer).
- **Was:** Restaurant in Schwyz. Urs Mörgeli kocht, Pia Gwerder führt den Service (laut MySwitzerland). Historisches Haus mit Stube, Terrasse.
- **Zielgruppe:** Gäste aus Schwyz und Umgebung, die essen gehen, reservieren oder einen Anlass planen.
- **Kontakt:** Grundstrasse 13, 6430 Schwyz. Tel. 041 811 18 88, info@obstmuehle.ch. Koordinaten 47.01931, 8.65806.
- **Öffnungszeiten (alte Website):** Mo–Mi und Fr–Sa morgens ab 08.30, nachmittags geschlossen, abends ab 16.30. Donnerstag Ruhetag. Sonn- und Feiertage morgens ab 09.30, abends ab 16.30. Schliesszeiten nennt die alte Seite nicht.
- **Local.ch-Stern «Wünscht keine Werbung»:** nein (geprüft 16.12.2026).
- **Seiten:** Einseiter (Hero, Gastgeber, Bilder-Slideshow, Öffnungszeiten mit Hinweis zur Karte, Reservation per mailto-Formular, Lage mit eigener Karte) + Impressum + Datenschutz. Code im Hauptordner für GitHub Pages.
- **Design (V2, nach Vorbildern brechts.de und michaeljordansteakhouse.com):** Stil «Holz, Papier, Messing». Logo: echtes Logo (roter Apfel als «O», grünes Blatt, Pinselschrift), hell als `img/logo-obstmuehle-hell.svg` in Kopf und Fuss. Farben: Holz #1d1510, Papier #f1ebe0 mit feiner Körnung, Messing #b48a4c (Rahmen) und #8a6630 (Schrift auf Papier), Messing hell #d2ad6e, Apfelrot #b8291f. Schriften: Barlow Condensed (Titel in Versalien), Caveat (kleine Handschrift-Zeilen), Alegreya Sans (Text), lokal, OFL. Eckige Knöpfe ohne Punkte, Bilder im Messingrahmen, Umriss-Titel, gepunktete Trennlinien.
- **Bilder:** alle von der alten Website (Stube, Braten, Teller, Wein, Küche, Tulpen, Gastgeber). Nur in geringer Auflösung vorhanden; bessere Originale beim Betrieb anfragen.
- **Offen:** Speisekarte mit Preisen (gibt es online nirgends), Schliesszeiten, Fotos in höherer Auflösung.
- **Sprache:** Deutsch (Schweiz), ss statt ß. Recht: Impressum nach UWG, Datenschutz nach revDSG.
- **Status:** Demo-Entwurf V2 (neues Design nach Entwurfsbildern) fertig und getestet (16.12.2026). Mail vom Nutzer selbst gesendet am 16.12.2026. Vorschau ohne Rückmeldung am 23.12.2026 offline nehmen.

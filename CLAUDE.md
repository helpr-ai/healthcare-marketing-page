# Helpr Healthcare website (helprhealthcare.ai)

We bouwen de publieke website van Helpr Healthcare: AI-gesprekken met medewerkers en patiënten in de zorg, voor ziekenhuizen, zelfstandige klinieken en andere zorgverleners. Helpr Healthcare is een onderneming van Sandstep Healthcare en Helpr.ai.

Het design en alle teksten zijn goedgekeurd (versie 3, overleg 1 december 2026). Dit project zet dat om naar een echte, snelle, toegankelijke website. Het is geen herontwerp.

## Bron van waarheid

- `reference/*.html` zijn de goedgekeurde pagina's. Ze werken los in de browser, met lettertypes en links. Neem opbouw, volgorde, teksten, kleuren en maten hieruit over.
- `docs/Helpr-Healthcare-concept-website-v3.pdf` laat zien hoe elke pagina eruit hoort te zien.
- `design/tokens.css` bevat alle kleuren, maten en rondingen als CSS-variabelen. Gebruik die variabelen; voeg geen nieuwe kleuren toe.
- Teksten neem je letterlijk over. Herschrijf, verkort of "verbeter" geen copy zonder akkoord van Jaap. Zie je een fout, meld die dan.

## Pagina's

| Bestand in reference | URL | Pagina |
| --- | --- | --- |
| index.html | / | Home |
| mto.html | /mto | Medewerkerstevredenheidsonderzoek (MTO) |
| pri.html | /pri | Prospectieve risico-inventarisatie (PRI) |
| intake-prem.html | /intake-prem | Intake en PREM |
| safety-culture-ladder.html | /safety-culture-ladder | Safety Culture Ladder voor de zorg |
| over-ons.html | /over-ons | Over ons |
| veelgestelde-vragen.html | /veelgestelde-vragen | Veelgestelde vragen |
| veiligheid-en-privacy.html | /veiligheid-en-privacy | Veiligheid en privacy (ankers #security, #verwerking, #privacy, #gegevensexport) |
| contact.html | /contact | Contact (ankers #kennismaking, #proefgesprek) |

De URL's zijn een voorstel; Erik beslist.

## Componenten om uit de referentie te halen

Kopbalk met logo, dropdown "Onze producten", Over ons, Veelgestelde vragen en de knop Contact · footer met de blokken Onze producten, Juridisch en Bel of mail, plus de regel over Sandstep Healthcare en Helpr.ai · hero met statuslabels · sectie met kop links en tekst rechts · kaartenrij · stappen "Hoe het werkt" · tabel "In het kort" · blauwe CTA-sectie met twee knoppen · FAQ-lijst · teamkaarten · formulier · agendablok.

## Vaste afspraken over de inhoud

Niet aanpassen zonder akkoord van Jaap:

- Sandstep Healthcare en Helpr.ai worden alleen in de footer genoemd, met links naar hun websites. Nergens anders op de site.
- Helpr Healthcare is **niet** gecertificeerd voor ISO 27001 of NEN 7510. Zet dat nergens, ook niet in metadata, structured data of alt-teksten.
- Spectrum Oogziekenhuis staat alleen op de site als praktijkvoorbeeld (de case bij Spectrum Oogziekenhuis ZGT op de pagina Safety Culture Ladder), nooit als proeftuin.
- Termen: "medewerkerstevredenheidsonderzoek (MTO)" bij de eerste vermelding op een pagina, daarna "MTO". "Adviseur kwaliteit en veiligheid", niet kwaliteitsfunctionaris. "Medisch specialist" altijd voluit.
- Functies van het team staan vast; neem ze letterlijk over uit `reference/over-ons.html`. Geen quotes bij het team.
- Er is geen adres; Helpr Healthcare heeft geen kantoor.
- Mailadressen: voorletter.achternaam@helprhealthcare.ai, algemeen info@helprhealthcare.ai.
- Schrijf in het Nederlands, met "u" naar de bezoeker. Gebruik typografische tekens in zichtbare tekst: ’ voor de apostrof en “ ” voor aanhalingstekens.
- Lange woorden zoals "medewerkerstevredenheidsonderzoek" krijgen in grote koppen afbreekpunten (`&shy;`), zodat ze op een telefoon niet buiten beeld lopen.

## Placeholders

Tekst tussen [vierkante haken] en de labels "Te bevestigen" zijn nog niet bekend of nog niet gecontroleerd. Laat ze in ontwikkeling zichtbaar staan. Maak een controle die de productiebuild laat falen zolang er nog placeholders of "Te bevestigen" in de gebouwde pagina's staan; `scripts/check-placeholders.sh` is een eerste versie. Vul ze nooit zelf in met verzonnen tekst.

## Techniek

- Stack en hosting kiest Erik. Uitgangspunt: een statische site, gehost in de EU, zonder backend als het kan.
- Lettertype zelf hosten uit `reference/fonts` (SIL Open Font License, `OFL.txt` meenemen). Geen Google Fonts vanaf Google-servers, vanwege privacy.
- Geen trackingcookies. Analytics alleen cookieloos en privacyvriendelijk, en alleen als Jaap dat wil.
- Contactformulieren sturen naar één adres (info@helprhealthcare.ai). Gebruik een verwerker in de EU; leg dat vast in de privacyverklaring.
- Kennismaking: agendakoppeling, bijvoorbeeld Calendly, met de keuze tussen online via Google Meet, telefonisch of op locatie. Een ingebedde agenda van een derde laadt scripts en cookies: laad die pas na een klik van de bezoeker, of link naar de boekingspagina.
- Proefgesprek: het formulier vraagt een link aan naar een kort AI-gesprek op het Helpr.ai-platform. Hoe die link wordt verstuurd, bepaalt Erik.
- De dropdown "Onze producten" moet met toetsenbord en op aanraakschermen werken. Op een telefoon is een menuknop nodig; die staat nog niet in het design. Ontwerp die in dezelfde stijl en laat hem aan Jaap zien.
- Toegankelijkheid: WCAG 2.2 AA. Klikbare elementen minimaal 44 px hoog, een zichtbare focusring (zie tokens), echte labels bij velden en één h1 per pagina.
- Per pagina een title en meta description in het Nederlands. Doe een voorstel en laat Jaap het goedkeuren. Verder: lang="nl", Open Graph, een sitemap en een favicon. Het logo staat als SVG in de kopbalk van de referentie.

## Werkwijze

1. Begin met tokens, lettertypes, kopbalk en footer, en daarna Home.
2. Vergelijk elke pagina naast de referentie op 1440 px en op 390 px breed.
3. Meld afwijkingen van het design of van de teksten, en verander ze niet stilzwijgend.

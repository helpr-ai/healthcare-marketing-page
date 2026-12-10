# Helpr Healthcare website: overdracht voor de bouw

Erik, in deze map zit alles om de website van Helpr Healthcare met Claude Code te bouwen.

Het design en de teksten zijn goedgekeurd: dit is versie 3, besproken met Peter en Robbert op 1 december 2026. Wat hieronder bij "Nog open" staat, moet nog worden aangeleverd of beslist. Dat houdt de bouw niet op.

## Wat er in de map zit

```
helpr-healthcare-website/
├── CLAUDE.md                  spelregels voor Claude Code (wordt bij elke sessie gelezen)
├── README.md                  dit bestand
├── reference/                 de negen goedgekeurde pagina's als losse HTML, met werkende links
│   ├── index.html … contact.html
│   └── fonts/                 Atkinson Hyperlegible Next (woff2, SIL Open Font License)
├── design/tokens.css          alle kleuren, maten en rondingen als CSS-variabelen
├── docs/Helpr-Healthcare-concept-website-v3.pdf   hoe elke pagina eruitziet
└── scripts/check-placeholders.sh   faalt zolang er placeholders of onbevestigde claims in de build staan
```

Open `reference/index.html` in je browser om door de site te klikken.

## Starten met Claude Code

1. Zet deze map in een nieuwe repository en open Claude Code in die map. Claude Code leest `CLAUDE.md` automatisch bij de start. Documentatie: https://docs.claude.com/en/docs/claude-code/overview
2. Een eerste opdracht die werkt:

> Lees CLAUDE.md en bekijk reference/ en docs/. Stel een stack en mappenstructuur voor (statische site, hosting in de EU) en wacht op mijn akkoord. Bouw daarna eerst de tokens, de lettertypes, de kopbalk en de footer, en dan Home. Vergelijk het resultaat met reference/index.html op 1440 en 390 pixels breed.

3. Daarna pagina voor pagina. Laat Claude Code bij elke pagina de vaste afspraken uit CLAUDE.md naast het resultaat leggen.

## Nog open

### Te bevestigen door jou, Erik

Deze punten staan op de pagina Veiligheid en privacy en op Over ons. Ze komen uit een concepttekst van Robert Heusinkveld en zijn niet gecontroleerd. Pas aan wat niet klopt; wat niet waar is, gaat eruit.

- [ ] Gegevens zijn versleuteld tijdens transport (TLS) en in rust, in de opslag en in de database.
- [ ] Verwerking buiten de EER en opslag binnen de EER, we verwerken geen klinische gegevens.
- [ ] Opnames worden verwijderd zodra het gesprek is uitgeschreven. Transcripten na 30 dagen.
- [ ] Verwerkte gegevens staan in de EU. 
- [ ] Klantgegevens worden niet gebruikt om AI-modellen te trainen. Klopt!
- [ ] Gegevensexport: hoe en in welk formaat, en wat gebeurt er met de gegevens bij het einde van de overeenkomst?
- [ ] Je eigen functie op Over ons: "Technical Co-founder". Klopt dat zo?

Helpr Healthcare is niet gecertificeerd voor ISO 27001 of NEN 7510. Dat staat bewust nergens op de site.

### Te regelen door jou (techniek)

- [ ] Stack en hosting in de EU, en DNS voor helprhealthcare.ai.
- [ ] Mail op het domein: info@helprhealthcare.ai en voorletter.achternaam@helprhealthcare.ai voor Peter, Robbert en Jaap.
- [ ] Formulierverwerking: beide formulieren komen binnen op info@helprhealthcare.ai, via een verwerker in de EU.
- [ ] Proefgesprek: hoe de bezoeker na het formulier een link naar een kort AI-gesprek op het Helpr.ai-platform krijgt.
- [ ] Kennismaking: agendakoppeling, bijvoorbeeld Calendly, met de keuze tussen online via Google Meet, telefonisch of op locatie. Afspreken in wiens agenda dat komt.
- [ ] Menu op de telefoon: dat staat nog niet in het design.
- [ ] Title en meta description per pagina, Open Graph-afbeelding, favicon en sitemap.

### Aan te leveren door Jaap en Sandstep

- [ ] Telefoonnummer: één algemeen nummer of persoonlijke nummers.
- [ ] Foto's van de zeven teamleden.
- [ ] Foto bij de PRI (multidisciplinair overleg) en bij de case op de pagina Safety Culture Ladder.
- [ ] Tekst voor de case bij Spectrum Oogziekenhuis ZGT: aanpak, aantal afdelingen en gesprekken, uitkomsten, ervaring van medewerkers en een quote. Ook akkoord van ZGT op publicatie.
- [ ] Privacyverklaring en algemene voorwaarden.
- [ ] Eén zin op Home staat nog ter discussie, over hoeveel tijd gesprekken in de zorg kosten. De huidige tekst is de goedgekeurde versie.

## Achtergrond

- Het design staat in een Claude-canvas en de teksten staan in een Claude-document; Jaap kan je beide laten zien. Deze map bevat dezelfde inhoud, je hebt ze niet nodig om te bouwen.
- Afspraken uit het overleg van 1 december:
  - de hoofdkop is "Inzicht in wat er speelt. Iedereen aan het woord.";
  - functies per rol binnen Helpr Healthcare, zonder quotes;
  - geen adres;
  - kennismaking via de agenda.

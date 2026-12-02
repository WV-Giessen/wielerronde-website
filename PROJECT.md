# Wielerronde van Giessen — website

Overdrachtsdocument. Dit bestand hoort in de opslagplaats te blijven staan, naast de site.
Neem het mee naar een volgende chat; dan hoeft het gesprek niet opnieuw opgebouwd te worden.

Laatst bijgewerkt: 2 december 2026

---

## 1. Waar het om gaat

Vijf vrijwilligers organiseren de Wielerronde van Giessen, onderdeel van de Giessense
Jaarmarkt. De oude site stond bij Strato, kostte €60 per jaar en was "onder constructie".
Doel: een betere site, zelf te beheren, voor bijna niets.

Vaste uitgangspunten, in elke beslissing gebruikt:

- **Geen vaste lasten behalve het domein.** Alles draait op gratis diensten.
- **Vijf beheerders zonder technische achtergrond.** Alles moet via een CMS kunnen,
  niemand hoeft code aan te raken.
- **Weinig bewegende delen.** Elke koppeling die kan stukgaan, is er een te veel.
  Daarom afgevallen: Google Drive-koppeling, automatische Instagram-feed.
- **Niets op één persoon.** Accounts op een gedeeld mailadres van de organisatie.

---

## 2. Huidige situatie

| Onderdeel | Waar | Status |
|---|---|---|
| Broncode en inhoud | GitHub, opslagplaats `WV-Giessen` | in gebruik |
| Hosting | Cloudflare Pages, gekoppeld aan GitHub | draait op een `.pages.dev`-adres |
| Beheer | Pages CMS (`app.pagescms.org`) | gekoppeld |
| Domein | `wielerrondegiessen.nl`, nog bij Strato | **nog niet verhuisd** |
| Oude site | Strato | draait nog, nog niet opgezegd |

De keten werkt zo: beheerder bewerkt in Pages CMS → Pages CMS schrijft naar GitHub →
Cloudflare bouwt automatisch → binnen een minuut staat het online. Er wordt nooit
handmatig geüpload naar Cloudflare.

---

## 3. Opbouw van de site

Statische site, geen framework, geen bouwstap. Vijf HTML-pagina's, één stijlbestand,
inhoud in losse json-bestanden die de pagina's bij het laden ophalen met `fetch`.

```
index.html          homepage
nieuws.html         losse nieuwsberichten, via ?b=<slug>
organisatie.html    wie we zijn en waarom
sponsoren.html      pakketten en FAQ
jaarmarkt.html      wat is de jaarmarkt + programma
stijl.css           alle opmaak
.pages.yml          configuratie van Pages CMS
images/             logo.png en koe.png (meegeleverd, terugval)
content/*.json      alle teksten
content/images/     uploads vanuit het CMS
```

### Waarom losse json-bestanden

Eerder stond de inhoud in `index.html` zelf. Dat is eruit gehaald zodat Pages CMS
er velden van kan maken. Elk json-bestand komt overeen met één onderdeel in het CMS-menu.

| Bestand | CMS-onderdeel |
|---|---|
| `site.json` | Algemene gegevens (datum, logo, headerfoto, kaart, partner, links, DBR) |
| `programma.json` | Programma |
| `weten.json` | Alles wat je moet weten (uitklapblokken) |
| `nieuws.json` | Nieuws |
| `organisatie.json` | Pagina Organisatie |
| `sponsorpagina.json` | Pagina Sponsor worden |
| `jaarmarkt.json` | Pagina Jaarmarkt |
| `instagram.json` | Instagram |
| `sponsors.json` | Sponsoren (goud/zilver/brons) |
| `uitslagen.json` | Uitslagen |

Elke pagina heeft een `standaard`-object in het script als terugval. Lukt het laden
niet, dan toont de site voorbeeldinhoud in plaats van een lege pagina.

---

## 4. Ontwerp

### Kleuren

| Kleur | Waarde | Herkomst | Gebruik |
|---|---|---|---|
| Groen | `#1C5D39` | de koe in het logo | hoofdkleur: balken, footer, tijden, uitklapblokken |
| Donkergroen | `#113E26` | afgeleid | vaste balk bovenaan, footer |
| Blauw | `#3978BD` | logo / WTC Maas-Waal | accent |
| Oranje | `#F47B20` | logo / WTC Maas-Waal | knoppen en actieve elementen |
| Diep blauw | `#0E3157` | afgeleid van het logoblauw | tekst op licht, knoptekst |

Groen is bewust de dragende kleur: dat is de kleur van de jaarmarkt, waar de ronde
onderdeel van is. Blauw en oranje horen bij WTC Maas-Waal, de technische partner,
en zijn teruggebracht tot accenten.

### Typografie

**Anton** voor koppen, **Barlow/Archivo** voor lopende tekst. Gekozen uit drie
concepten (Anton, Poppins, Zilla Slab). Anton is smal en hoog, waardoor de titel groot
kan zonder breed te worden — passend bij een koersposter.

### Indeling van de kop

Gekozen uit drie varianten (schuine banden, groene sjerp over de foto, groene band
onderaan). Het is "schuine banden" geworden:

1. Vaste groene balk met hoofdstukknoppen en Inschrijven; blijft staan bij scrollen.
2. Banner met foto, groene band linksboven die naar rechts in de foto oplost,
   logo er groot overheen, en rechtsboven de witte knoppen Organisatie / Jaarmarkt /
   Sponsoring — die scrollen wel weg.
3. Eén groene balk eronder met de afteller rechtsboven en de datumregel linksonder.

Onderweg gesneuveld en waarom:
- *Twee balken (oranje + blauw) onder elkaar* — te veel gekleurde stroken boven de vouw.
- *Logo klein in de kopbalk* — de naam stond dan twee keer in beeld.
- *Gezette titel in plaats van het logo* — het logo is herkenbaarder.
- *Losse CTA-knoppen in de banner* — overbodig; inschrijven staat rechtsboven én per
  wedstrijd in het programma.

### Valkuil: dubbele klassenamen

De knoppenrij in de kopbalk heette eerst `rij`, net als een programmaregel. Daardoor
kreeg die rij de lichtgrijze achtergrond van een programmaregel mee, afgekapt op de
breedte van de knoppen. De kopbalk gebruikt nu `navrij`. Let hierop bij nieuwe
onderdelen: `rij`, `wie`, `tijd`, `kop` en `tekst` zijn al in gebruik.

### Programma

Eén kleur voor alle wedstrijden, titels in hoofdletters, geen onderregels. De
Inschrijven-knop verschijnt rechts zodra je over een regel beweegt; op aanraakschermen
staat hij altijd zichtbaar. De link is per wedstrijd in te stellen in het CMS.

---

## 5. Beslissingen en afwegingen

### CMS: Pages CMS

Afgewogen tegen Sveltia CMS. Pages CMS gekozen omdat de eigenaar medewerkers per e-mail
kan uitnodigen; die hoeven dan geen eigen GitHub-account. Sveltia is technisch mooier
en werkt beter op mobiel, maar vraagt een eigen OAuth-opzet en een account per beheerder.

Let op: Pages CMS werkt **alleen met GitHub**, niet met GitLab. Daar is op gestuit.

### Sponsorlogo's: niet uit Google Drive

Eerst ingebouwd als Drive-koppeling, daarna weer verwijderd. Reden: dat vraagt een
Google Cloud-account met betaalgegevens voor een API-sleutel. De logo's gaan nu via
het CMS, dat de bestanden in `content/images/` zet.

### Instagram: handmatig uitgelichte berichten

Meta heeft de oude Basic Display API in december 2024 uitgezet. De Graph API vraagt
een business-account, een Meta-app en een sleutel die elke zestig dagen ververst moet
worden — te fragiel voor vrijwilligers. Nu: beheerder plakt een link naar een bericht
in het CMS, de site sluit dat bericht in. Het script van Instagram wordt alleen geladen
als er echt berichten zijn.

### Kaart: Google Maps zonder API-sleutel

Via `maps.google.com/maps?q=...&output=embed`. Geen sleutel nodig. Locatie en
zoomniveau staan in het CMS.

### Contactformulier: zonder server

Het formulier stelt een `mailto:`-link samen en opent de mailclient. Geen server,
geen kosten. Upgrade mogelijk naar Formspree of een Cloudflare Worker.

### Bedragen van sponsorpakketten

Bewust niet op de site. In de FAQ staat als eerste vraag "Wat kost een pakket?"
met als antwoord dat dat persoonlijk besproken wordt — zonder die vraag haken mensen af.

### Cookies

Twee onderdelen plaatsen cookies van derden: de ingesloten Google-kaart en de
Instagram-berichten. Er is nog geen cookiemelding. Bewuste keuze voor nu, aandachtspunt
als jullie het netjes willen doen.

---

## 6. Feitelijke gegevens

**Editie 2027:** zaterdag 11 september 2027, 42e editie. Eerste start 14.00 uur.
(2024 was editie 39, 2026 editie 41.)

**Start en finish:** Parallelweg, ter hoogte van de Twee Zalmenstraat.
**Parcours:** Parallelweg – Ruyterwaert – Guldenaerde – Groenstraat – Den Heuvel –
Burgstraat – Parallelweg. Sportklasse en derny's: 40 ronden, circa 38 km.

**Programma (overgenomen van 2026, nog te bevestigen voor 2027):**

| Tijd | Onderdeel |
|---|---|
| 14.00 | Loopfietsen en Dikke Banden Race (2-4, 5-6, 7-8, 9-10, 11-12 jaar) |
| 14.45 | Dernywedstrijd 1 (genodigden) |
| 15.15 | Senioren mannen, B-categorie |
| 16.15 | Dernywedstrijd 2 (genodigden) |
| 16.45 | Senioren mannen, A-categorie |
| 18.00 | Dernywedstrijd 3 (genodigden) |
| 18.30 | Dernywedstrijd regio |

**Inschrijven:** senioren via de KNWU, €5. Loopfiets en Dikke Banden Race gratis,
ook op de dag zelf tot een half uur voor aanvang bij start/finish.

**Organisatie:** Stichting Jaarmarkt Giessen. Technische ondersteuning: WTC Maas-Waal
(de "powered by" in de banner). Reglement: KNWU.

**Sponsorpakketten:** goud, zilver en brons. Inhoud staat op de sponsorpagina;
bedragen stonden op de flyer van 2024 op €250, €150 en €75 — niet op de site vermeld.

**Let op:** de pagina `jaarmarkt-giessen.nl/wielrennen` toont een afwijkend programma
met een extra derny om 14.15. Die pagina is verouderd; de flyer is leidend.

---

## 7. Wat nog open staat

**Met voorrang**

- [ ] **Domein verhuizen** van Strato naar Cloudflare. Zie de DNS-checklist.
      Risico: de e-mail op het domein. MX- en TXT-records eerst vastleggen.
- [ ] **Foto's.** Alle blauwe vlakken zijn plaatshouders. De banner heeft een
      liggende foto nodig van minimaal 1600 px breed; de actie het best rechts van
      het midden, want linksboven ligt de groene band en het logo.
- [ ] **Logo zonder website- en Instagramregel.** Die staan nu in het logo en zijn
      op de site overbodig. Vraag ook om een vectorversie (.ai, .eps of .svg);
      het huidige bestand is 500 px breed en wordt zacht op grote schermen.
- [ ] **Inschrijflink vernieuwen.** Wijst nu naar het KNWU-event van 2026.
- [ ] **Datum en programma 2027 bevestigen** zodra de vergunning en de
      KNWU-kalender rond zijn.

**Daarna**

- [ ] Sponsorlogo's goud en zilver uploaden, bronsnamen invullen
- [ ] De vijf organisatoren invullen op de organisatiepagina, met portretfoto's
- [ ] Bezoekersaantallen invullen in de sponsor-FAQ
- [ ] Kaart: coördinaten van start/finish instellen
- [ ] E-mailoplossing regelen voor `info@wielerrondegiessen.nl` na opzeggen Strato
      (bijvoorbeeld Cloudflare Email Routing, gratis doorsturen naar Gmail)
- [ ] Overwegen: doorverwijzing van `rondevangiessen.nl` als dat domein van jullie is
- [ ] Overwegen: cookiemelding
- [ ] Overwegen: oude adressen uit drukwerk laten werken, zoals
      `wielerrondegiessen.nl/dikke-banden-race`

---

## 8. Werkwijze voor een volgende chat

Begin een nieuwe chat met:

1. Dit bestand (`PROJECT.md`)
2. De huidige zip van de site, of de link naar de opslagplaats

En een zin als: *"Dit is de stand van zaken, zie PROJECT.md. Ik wil [...]"*

Werk dit bestand aan het eind van elke sessie bij, zodat het de enige bron blijft.
Zo hoeft geen enkel gesprek eindeloos door te lopen.

**Praktisch bij het uploaden:** de bestanden gaan altijd naar GitHub, nooit naar
Cloudflare. `.pages.yml` begint met een punt en wordt door Windows en macOS verborgen;
dat bestand wordt het vaakst vergeten. Json-bestanden horen in de map `content`, niet
in de hoofdmap.

# SPEC — Blue Bricks Kandidatenassessment

## Tech Stack
- Vanilla HTML + CSS + JS in één `index.html`
- Google Fonts (Poppins) via CDN
- LocalStorage voor persistentie
- Hash-routing: `/` = kandidaat, `/#hr` = HR-view
- Vercel deploy: push naar GitHub → automatisch live

---

## Schermen

### [MVP] Kandidaat — Startscherm (`/`)
- Naam invoerveld (verplicht)
- Introductietekst (Blue Bricks tone of voice)
- Knop "Aan de slag →"

### [MVP] Kandidaat — Vragenflow
- 40 vragen, één per scherm
- Voortgangsbalk + label "Vraag X van 40"
- Subcompetentielabel zichtbaar
- 4 klikbare antwoordblokken (scores verborgen)
- Knoppen "Vorige" / "Volgende vraag →" (Volgende inactief zonder selectie)
- Volgorde: 20× Analytisch → 20× Resultaatgerichtheid

### [MVP] Kandidaat — Resultatenscherm
- Totaalscore (0–100) prominent
- Score + balk per subcompetentie
- Niveau-label per subcompetentie (Uitzonderlijk / Sterk / Solide / Ontwikkeling nodig / Onvoldoende)
- Rode vlag melding (als van toepassing) — geen score benoemen
- Geen geschikt/niet-geschikt oordeel
- Slottekst

### [MVP] HR — Kandidatenoverzicht (`/#hr`)
- Tabel: naam, datum, totaalscore, niveau-oordeel, rode vlag icoon
- Kleurcodering: groen / oranje / rood
- Sortering: nieuwste bovenaan
- Doorklikken naar detail

### [MVP] HR — Kandidaatdetail
- Scores per subcompetentie (incl. gewogen waarden)
- Geschikt/niet-geschikt per niveau (medior + senior)
- Rode vlag sectie indien van toepassing
- Printknop

---

## Datamodel (localStorage key: `bluebricks_results`)

```json
[
  {
    "id": "uuid-v4",
    "naam": "Jan de Vries",
    "datum": "2026-03-23T14:32:00",
    "antwoorden": [3, 1, 2],
    "scores": {
      "probleemdiagnose": 72,
      "informatiestructurering": 65,
      "procesinzicht": 80,
      "it_business_vertaling": 68,
      "eigenaarschap": 76,
      "klantimpact": 60,
      "prioritering_onder_druk": 55,
      "doorzettingsvermogen": 70
    },
    "competentiescores": {
      "analytisch": 71.6,
      "resultaatgerichtheid": 67.25
    },
    "totaal": 69.4,
    "rode_vlag": false,
    "geschikt_medior": true,
    "geschikt_senior": false
  }
]
```

---

## Scoringslogica

```
subcompetentiescore = (behaalde punten / 20) × 100

analytisch = (probleemdiagnose × 0.35) + (it_business_vertaling × 0.30)
           + (procesinzicht × 0.20) + (informatiestructurering × 0.15)

resultaatgerichtheid = (eigenaarschap × 0.35) + (klantimpact × 0.30)
                     + (prioritering_onder_druk × 0.20) + (doorzettingsvermogen × 0.15)

totaal = (analytisch + resultaatgerichtheid) / 2
```

Drempelwaarden:
- Medior: totaal ≥ 60 én geen subcompetentie < 45
- Senior: totaal ≥ 75 én geen subcompetentie < 55
- Rode vlag: probleemdiagnose < 40 OF eigenaarschap < 40

---

## MVP vs. Nice-to-have

| Feature | Status |
|---------|--------|
| Volledige vragenflow 40 vragen | MVP |
| Kandidatenresultatenscherm | MVP |
| HR overzicht + detail | MVP |
| Printfunctie (browser print) | MVP |
| LocalStorage persistentie | MVP |
| Rode vlag signalering | MVP |
| Animaties / transitions | Nice-to-have |
| Export naar CSV | Nice-to-have |
| Filteropties HR-tabel | Nice-to-have |
| Vraagvolgorde randomiseren | Nice-to-have |

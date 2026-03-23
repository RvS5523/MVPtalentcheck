# Fase 4 — HR-view + Vercel Deploy

## Doel
HR kan kandidatenresultaten bekijken. App staat live op Vercel.

## Wat we bouwen

### HR Kandidatenoverzicht (`/#hr`)
- Tabel: naam | datum | totaalscore | oordeel | rode vlag
- Kleurcodering rijen: groen (geschikt medior) / oranje (bespreekbaar) / rood (niet geschikt)
- Rode vlag icoon (⚑) indien van toepassing
- Sortering: nieuwste bovenaan
- Klikbaar naar detail

### HR Kandidaatdetail
- Alle subcompetentiescores + niveau-labels
- Gewogen competentiescores
- Rode vlag sectie met vermelding welke subcompetentie
- Geschikt/niet-geschikt per niveau (medior + senior)
- "← Terug naar overzicht" knop
- Printknop (window.print())

### Vercel Deploy
- `vercel.json` toevoegen voor correcte routing (optioneel, hash-routing werkt zonder)
- README met deploy-instructies
- Git commit + push naar GitHub
- Vercel koppelen aan GitHub repo

## Oplevering
- HR-view volledig functioneel
- App live op Vercel-URL
- Git commit: `feat: fase 4 — HR-view, kandidaatdetail, deploy`

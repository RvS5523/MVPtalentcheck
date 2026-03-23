# Fase 3 — Scoringslogica + Kandidaatresultaten + LocalStorage

## Doel
Na invullen ziet kandidaat zijn resultaten. Resultaat wordt opgeslagen in localStorage.

## Wat we bouwen
- Scoringslogica exact conform scoringsmodel:
  - Subcompetentiescore = (punten / 20) × 100
  - Gewogen competentiescores
  - Totaalscore
  - Rode vlag check (probleemdiagnose < 40 OF eigenaarschap < 40)
  - Geschikt medior/senior bepalen
- Kandidaatresultatenscherm:
  - Naam prominent
  - Totaalscore (groot)
  - Scorebalken per subcompetentie + niveau-label
  - Rode vlag melding (geen score, geen oordeel)
  - Slottekst
- Resultaat opslaan in localStorage als JSON-object (zie SPEC.md datamodel)

## Oplevering
- Scores kloppen aantoonbaar (test met bekende antwoorden)
- Resultaten zichtbaar na afronding
- Data staat in localStorage
- Git commit: `feat: fase 3 — scoring, resultaten, localStorage`

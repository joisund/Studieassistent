# BMAD-plan for Studieassistent

Studieassistent bruker BMad Method 6.12.4 med Core og BMad Method (`bmm`) i Codex. Vi starter med å avgrense en idé for én student og én typisk uke. Produktutkastet kan tas opp igjen i en ny Codex-samtale.

## Arbeidsflyt

| Rekkefølge | Ferdighet i Codex | Hva vi trenger ut av steget |
| --- | --- | --- |
| Nå | `$bmad-product-brief` | Gå gjennom [produktutkastet](../_bmad-output/planning-artifacts/briefs/brief-Studieassistent-2026-11-29/brief.md). Avklar hva første test skal lære oss og om den bør dekke ukeplan, øving eller møtet mellom dem. |
| Deretter | `$bmad-prd` | Beskriv kravene til den valgte brukerflyten, grensene for første versjon og hvordan vi skal vite om den fungerer. |
| Etter krav | `$bmad-ux` | Skisser hvordan en student legger inn ei uke, velger en studieøkt og flytter den når planen endres. Tilpass flyten til omfanget i PRD-en. |
| Etter krav og UX | `$bmad-architecture` | Ta stilling til lagring, innlogging, eventuell behandling av studiemateriale og drift på egen server ut fra de avklarte behovene. |
| Før utvikling | `$bmad-create-epics-and-stories` og `$bmad-sprint-planning` | Del opp arbeidet i historier med akseptansekriterier. Sjekk om planen er klar for implementering og lag sprintstatus. |

Bruk `$bmad-help` for å se hva som er tilgjengelig etter hvert steg. `$bmad-brainstorming` kan brukes hvis produktutkastet avdekker flere retninger som trenger en egen idéøkt.

## Reproduser oppsettet

1. Sørg for at `node`, `npm` og `uv` finnes på `PATH`.
2. Kjør `npx --yes bmad-method@6.12.4 install --directory . --modules bmm --tools codex --yes` fra repoets rot.
3. Åpne mappen i en ny Codex-samtale og kjør `$bmad-help`.

Installasjonen legger Codex-ferdighetene i `.agents/skills/` og BMad-skriptene i `_bmad/`. De installeres lokalt med den versjonsfestede kommandoen. Felles språkinnstillinger ligger i [`_bmad/custom/config.toml`](../_bmad/custom/config.toml). Delte dokumenter og beslutninger ligger i `_bmad-output/`.

Se [BMad Method 6.12.4](https://github.com/bmad-code-org/BMAD-METHOD/tree/v6.12.4) for versjonsspesifikk dokumentasjon.

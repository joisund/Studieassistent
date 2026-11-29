# Studieassistent

En planlagt nettapp for studenter som kombinerer jobb og studier. Målet er å samle fag, frister og vakter i én realistisk ukeplan og gjøre det enkelt å øve på riktig tema når det blir tid.

## Hvorfor Studieassistent?

Ideen kommer fra erfaringen med et fag der en fast ukeplan gjorde det lettere å jobbe jevnt. Med skiftende turnus er det vanskeligere å få til den samme rytmen på tvers av fag. Kalenderen kan fortelle når en vakt begynner, og læringsplattformen når en oppgave skal leveres. Studenten må fortsatt finne ut hva som er mulig å gjøre mellom de to.

Studieassistent utforsker hvordan en ukeplan kan knytte tilgjengelig tid til konkrete studieøkter. Et kvarter før en kveldsvakt kan passe til noen flashcards. En lengre økt senere i uka kan brukes på en oppgave om det studenten syntes var vanskelig. Hvis en vakt flyttes, bør planen gjøre det lett å finne et nytt tidspunkt.

## Hva prosjektet utforsker

| Idé | Hva det kan bety i praksis |
| --- | --- |
| Ukeplan | Se fag, innleveringer og vakter samlet. Få forslag til studieøkter, med mulighet til å flytte eller endre dem. |
| Øving med kilde | Lag flashcards eller øvingsoppgaver fra egne notater eller annet tillatt materiale. Vis hvilken side eller hvilket lysbilde en oppgave bygger på når kilden kan identifiseres. |
| Oppfølging mellom økter | Bruk det studenten syntes var vanskelig i en kort økt til å foreslå en oppgave i neste lengre økt. |

## Hvor står prosjektet?

Prosjektet er i idé- og planleggingsfasen. Ukeplan og øving med kilde er kandidater som skal vurderes i produktarbeidet. Omfanget for første test, teknologistakk, integrasjoner og eventuell bruk av KI er åpne valg.

- [Produktutkast](_bmad-output/planning-artifacts/briefs/brief-Studieassistent-2026-11-29/brief.md) med hypoteser, en fiktiv studieuke og spørsmål for første planleggingsøkt.
- [BMAD-plan](docs/bmad.md) med installasjon og rekkefølgen fra produktutkast til utviklingsklare oppgaver.
- [Oppsett på egen server](docs/server.md) med lokal kontroll og separat publisering på ønsket domene.

## Kom i gang

```powershell
git clone https://github.com/joisund/Studieassistent.git
cd Studieassistent
```

Etter kloning kan du åpne den lokale filen `site/index.html` i nettleseren for å se prosjektsiden og en fiktiv uke. For å kjøre det samme oppsettet som er klargjort for serveren, bruk Docker med Compose.

```powershell
docker compose up -d --wait
```

Siden er da tilgjengelig på `http://127.0.0.1:18082`. Bruk `docker compose down` for å stoppe den. Du kan også se den på [studie.bussassistent.com](https://studie.bussassistent.com).

### Planlegging i Codex

Installer BMad med Node.js, npm og `uv` tilgjengelig i terminalen.

```powershell
npx --yes bmad-method@6.12.4 install --directory . --modules bmm --tools codex --yes
```

Åpne prosjektmappen i Codex. Kjør `$bmad-help` for å se arbeidsflytene, eller bruk `$bmad-product-brief` for å gå gjennom produktutkastet.

## Data i repoet

Repoet er offentlig. Bruk fiktive eksempler og hold faktisk turnus, personopplysninger, pensumfiler og API-nøkler utenfor Git.

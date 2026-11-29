# Prosjektsiden på egen server

`site/` er den statiske prosjektsiden. Den inneholder et fiktivt eksempel og en lenke til GitHub. Appens innlogging, lagring og behandling av studiemateriale avklares i BMAD-planen.

## Start på Ubuntu

På en Ubuntu-server med Git og Docker Compose, bruk en egen mappe som driftsbrukeren kan skrive til. Ved senere oppdatering, kjør `git pull --ff-only` i den samme mappen.

```bash
git clone https://github.com/joisund/Studieassistent.git
cd Studieassistent
docker compose config --quiet
docker compose up -d --wait
curl --fail --silent --show-error http://127.0.0.1:18082/ -o /dev/null
curl --fail --silent --show-error http://127.0.0.1:18082/styles.css -o /dev/null
```

Compose-prosjektet heter `studieassistent` og port `18082` lytter bare på serverens loopback-adresse. Sjekk at porten er ledig på serveren før første oppstart. Kjør `docker compose ps` for å se status og `docker compose down` fra prosjektmappen for å ta siden ned.

Fra en annen maskin kan du se siden uten å publisere den ved å bruke SSH-portvideresending.

```bash
ssh -N -L 127.0.0.1:28082:127.0.0.1:18082 bruker@server
```

Åpne `http://127.0.0.1:28082` i nettleseren mens SSH-økten kjører.

## Egen HTTPS-adresse

Publiser Studieassistent med en egen vertsnavnrute for `studie.bussassistent.com` i serverens HTTPS-proxy eller Cloudflare Tunnel. Ruten skal peke til `http://127.0.0.1:18082` når den lokale HTTP-kontrollen er bestått. Bruk `studie.bussassistent.com` i DNS, og verifiser både forsiden og stilarket over HTTPS fra en annen maskin.

For Cloudflare er fremgangsmåten beskrevet under [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/).

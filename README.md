<p align="center"><img src="branding/logo.svg" alt="Wisselweer-logo" width="120"></p>

# Wisselweer

*Het juiste moment om te wisselen.*

Wisselweer adviseert wanneer je van zomer- naar winterbanden wisselt (en terug), op basis van de weersverwachting voor jouw locatie en jouw rijmomenten.

> **Status: MVP, in ontwikkeling.** De adviesregels zijn ongevalideerde heuristieken: niet gekalibreerd aan bandenprestaties, ongevallen of klimaatdata. Zie [docs/advice-rules.md](docs/advice-rules.md). Het advies is indicatief en geen veiligheidsgarantie.

## Wat is het

- **Engine** (`wisselweer.core`): pure, uitlegbare adviesberekening. Geen percentages of gladheidskansen; elke uitkomst heeft redenen en onzekerheden.
- **Self-hosted app** (`wisselweer.api` + `wisselweer.web`): beheer van voertuigen, bandensets, garages en advies, met lokale SQLite-database en privé webinterface.
- **Landelijk `advice.json`**: een anoniem landelijk advies volgens [docs/public-advice-contract.md](docs/public-advice-contract.md). De privé-app duwt dat bestand naar een map of via SFTP naar een server. De publieke site van wisselweer.nl wordt apart onderhouden; iedereen kan het bestand gebruiken (eigen site, Home Assistant). De app heeft geen verbinding met zo'n site.

## Functies

- Wisseladvies per voertuig: richting volgt de gemonteerde set, met waarschuwingen (vorst, sneeuw, gladheid), datum of periode en stabiliteit (hysterese). Het advies rekent met de eigen locatie, het rijprofiel (temperatuur op je rijtijden) en de wisselmethode: zelf wisselen of via een garage, met voorbereidingstijd ("plan het wisselen" of "plan een afspraak" uiterlijk). Daardoor kan het afwijken van het landelijke advies.
- "Zet in agenda": een `.ics`-bestand per voertuig met de wisseldag en een herinnering (voorbereidingstijd vooraf), en per garage-afspraak met het tijdstip en de garage als locatie, voor Apple Agenda, Google Agenda of Outlook. Zonder externe dienst.
- Kenteken opzoeken bij RDW Open Data: merk, type en bouwjaar vooraf invullen en openstaande terugroepacties tonen (alleen op verzoek, uit te zetten): [docs/providers.md](docs/providers.md#rdw-kenteken).
- Meerdere voertuigen en bandensets, profieldiepte- en kilometerregistratie, wisselhistorie. Een set kan uit groepen banden bestaan (eigen DOT-code, aankoopdatum, merk en 3PMSF-symbool per groep; leeftijdswaarschuwing uit de DOT-code, banden per groep vervangen), met merk- en typesuggesties.
- Eén foto per voertuig (alleen in de privé-webinterface): wordt in de browser verkleind, EXIF/GPS wordt verwijderd en de foto komt nooit in `advice.json` of op een publieke site.
- Garages en afspraken; een `mailto:`-link voor de garage (de app verstuurt zelf niets).
- REST API (`/api/v1`) met sessie of Bearer-token, bijvoorbeeld voor Home Assistant: [docs/api.md](docs/api.md).
- Kilometerstand automatisch uit Home Assistant (elk merk met een odometer-sensor): [docs/home-assistant.md](docs/home-assistant.md).
- Locatie invullen zonder coördinaten op te zoeken: zoeken op adres, postcode of plaats (Nominatim, instelbaar of uit te zetten) en "Gebruik mijn locatie": [docs/providers.md](docs/providers.md#geocoderen).
- Landelijk advies en publicatie van `advice.json`: [docs/publishing.md](docs/publishing.md).
- Optioneel in `advice.json`: winterbandenregels per land (`WISSELWEER_PUBLISH_COUNTRIES`, informatief, geen juridisch advies) en een 14-daagse vooruitblik (`outlook`): [docs/regulations.md](docs/regulations.md), [docs/public-advice-contract.md](docs/public-advice-contract.md).
- Vergelijking van weerbronnen (diagnostisch, er wordt niets gecombineerd) en een backtest-commando: [docs/backtesting.md](docs/backtesting.md).
- Interface volledig in het Nederlands (`nl-NL`, `nl-BE`), Engels (`en`) en Duits (`de-DE`) via i18n-bestanden; de taal volgt de browser (`Accept-Language`) tot je in de footer zelf een taal kiest.

## Snelle start (lokaal)

Vereist Python 3.12+ en [uv](https://docs.astral.sh/uv/).

```
uv sync
cp .env.example .env            # zet minstens WISSELWEER_CONTACT
uv run wisselweer create-admin --username jouwnaam
uv run wisselweer serve         # http://127.0.0.1:8000
```

De server luistert standaard alleen lokaal. Zie [SECURITY.md](SECURITY.md) voor toegang van buitenaf.

## Installeren

Met Docker (Compose v2), alleen bereikbaar op `127.0.0.1:8000`:

```
curl -fsSLO https://github.com/Roeltje/Wisselweer/releases/latest/download/docker-install.sh
bash docker-install.sh
cd wisselweer && docker compose exec wisselweer wisselweer create-admin --username jouwnaam
```

Het script haalt `compose.yaml` en het image (`ghcr.io/roeltje/wisselweer`, amd64 en arm64, met herkomstverklaring) van de release, maakt `.env` met een gegenereerde sleutel en maakt bij een update eerst een back-up. Het image wordt in CI bij elke wijziging gebouwd en gestart (amd64). Details, zelf bouwen, publiceren en back-up: [docs/install-docker.md](docs/install-docker.md).

Als dienst zonder Docker: [Debian/Ubuntu-LXC](docs/install-lxc.md) (in de praktijk getest op Debian 13).

## Configuratie

Alle instellingen staan als `WISSELWEER_*`-variabelen in [`.env.example`](.env.example) (host, poort, data-map, weerbron, API-keys, publicatie). Secrets horen alleen in `.env` of de omgeving, nooit in de repository.

## Weerbronnen en bronvermelding

| Bron | Gebruik | Licentie/bronvermelding |
|---|---|---|
| MET Norway (standaard) | verwachting | CC BY 4.0, "Weerdata: MET Norway" |
| Open-Meteo | verwachting | CC BY 4.0; de gratis host is niet-commercieel |
| Bright Sky (DWD) | verwachting en waarnemingen | DWD open data; publieke instantie niet-commercieel |
| KNMI Data Platform | waarnemingen (API-key nodig); verwachting niet beschikbaar | CC BY 4.0 |
| Weather Underground PWS | eigen station, waarnemingen (adapter; nog niet in het advies gebruikt) | voorwaarden van Weather Underground |

Details, variabelen en beperkingen: [docs/providers.md](docs/providers.md). Gebruik van MET Norway vereist een contactadres in de User-Agent (`WISSELWEER_CONTACT`).

## Privacy

Voertuig-, band-, garage- en locatiegegevens blijven in je eigen database. Naar weerbronnen gaan alleen afgeronde coördinaten (4 decimalen) en, bij MET Norway, je contactgegeven in de User-Agent. Alleen als je op "Zoek coördinaten" klikt, gaat de ingetypte zoektekst via de server naar de geocoder (standaard OpenStreetMap Nominatim); die tekst wordt niet opgeslagen, alleen de afgeronde coördinaten. Alleen als je bij een voertuig op "Gegevens ophalen bij RDW" klikt, gaat het kenteken via de server naar RDW Open Data. Het gepubliceerde `advice.json` bevat uitsluitend een anoniem landelijk advies, gebouwd uit een allowlist; er gaan geen kentekens, namen of e-mailadressen in en geen eigen locaties.

## Documentatie

- [ARCHITECTURE.md](ARCHITECTURE.md): ontwerp en contract
- [docs/STATUS.md](docs/STATUS.md): voortgang
- [ROADMAP.md](ROADMAP.md)
- [docs/advice-rules.md](docs/advice-rules.md), [docs/providers.md](docs/providers.md), [docs/api.md](docs/api.md), [docs/home-assistant.md](docs/home-assistant.md)
- [docs/publishing.md](docs/publishing.md), [docs/public-advice-contract.md](docs/public-advice-contract.md), [docs/regulations.md](docs/regulations.md)
- [docs/backtesting.md](docs/backtesting.md), [docs/testing.md](docs/testing.md), [docs/examples/](docs/examples)
- [docs/install-docker.md](docs/install-docker.md), [docs/install-lxc.md](docs/install-lxc.md), [docs/releasing.md](docs/releasing.md), [CHANGELOG.md](CHANGELOG.md)
- [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md)

## Hoe Wisselweer gebouwd is

Wisselweer is ontwikkeld met [Claude Code](https://claude.com/claude-code). De maker schreef de projectopdracht, nam de product- en ontwerpbeslissingen en beoordeelde het resultaat. De AI deed het ontwerp- en programmeerwerk in vaste rollen:

- **Architect** (Claude Opus): legde het ontwerp vast in [ARCHITECTURE.md](ARCHITECTURE.md), knipte het werk in fases, controleerde elk resultaat, draaide de tests en deed de commits.
- **Bouwers** (Claude Sonnet): implementeerden per fase één afgebakend deel, zoals de advies-engine, de weerbronnen, de database of de webinterface, met tests.

Elke fase eindigde pas als de tests slaagden en de architect het werk had nagekeken. De werkwijze en de vaste regels staan in [`.claude/skills/wisselweer-build/SKILL.md`](.claude/skills/wisselweer-build/SKILL.md). Commits van de AI zijn herkenbaar aan de regel `Co-Authored-By: Claude`.

## Licentie

Wisselweer is vrije software onder de [GNU Affero General Public License v3.0](LICENSE).
Je mag het gebruiken, aanpassen en verspreiden. Wie een aangepaste versie verspreidt of als online dienst aanbiedt, moet de broncode daarvan onder dezelfde licentie beschikbaar stellen.
Naam en logo vallen hier niet onder, zie [TRADEMARKS.md](TRADEMARKS.md).

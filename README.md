<p align="center">
  <img src="docs/brand/initpad-icon-256.png" alt="" width="88" height="88">
</p>

<h1 align="center">InitPad</h1>

<p align="center">
  <a href="https://github.com/kudrle01/initpad/actions/workflows/ci.yml"><img src="https://github.com/kudrle01/initpad/actions/workflows/ci.yml/badge.svg" alt="Kontroly repozitáře"></a>
</p>

InitPad je interní vývojářská platforma pro školy, menší týmy a firemní
sandboxy. Z jednoho formuláře připraví soukromý Git repozitář, výchozí kód,
CI pipeline a zvolený tok `dev → test → prod`, `dev → prod` nebo jen
chráněnou produkci. Vývojář tak nemusí pro každý projekt znovu skládat
Docker, CI/CD a základní provozní konfiguraci.

Projekt vzniká jako praktická část diplomové práce na Vysoké škole ekonomické
v Praze. Cílem není nahradit Kubernetes nebo velké platform-engineering
produkty. InitPad zkoumá, jak lze jejich hlavní principy zpřístupnit v menším,
srozumitelném a samostatně nasaditelném systému.

## Stav projektu

| Část                  | Stav                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Self-hosted platforma | Nejnovější veřejný podepsaný release `0.2.51` (bezpečnostní vydání s opravenými npm závislostmi platformy a šablonami NestJS, Django, Laravel, Nette a Symfony, Node.js 26.15.1 a Agentem 0.18.1; stabilní adresa aplikace za proxy kontejnerem s Agentem 0.18, vypnuté Actions v zrcadlech CI akcí, drobné opravy webu z uživatelského testu včetně nepřeříznutého podtržení adresy prostředí; prošel anonymním auditem, živá acceptance zatím neproběhla); živou candidate acceptance aktualizace tlačítkem **Install update** z `0.2.35` prošly v lokálním Dockeru `0.2.36` (zachování dat a workloadů, health-gated rollback) i `0.2.37` (vestavěný Docker funguje po aktualizaci bez úpravy `.env`); recovery bootstrap z `0.2.9` byl ověřen na `0.2.10` |
| InitPad Agent         | Doporučený release `0.18.2` (bezpečnostní vydání: opravené produkční npm závislosti, funkčně shodný s `0.18.0` a `0.18.1`); ověřen anonymním auditem, v Docker labu byl ověřen `0.18.0`, živá acceptance na hostu zatím neproběhla. Reboot, migrace control-plane URL i bezpečný rollback ověřeny na samostatném Linux hostu u `0.14.3`                                                                                                                                                                                                                                  |
| Hosted SaaS           | Ve vývoji; nejde zatím o produkční deployment profil                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

Release assets, checksumy a OCI images jsou veřejné a ověřitelné bez GitHub
credentials. Aktuální omezení a podmínky produkčního použití jsou v
[release readiness](docs/RELEASE_READINESS.md).

## Hlavní funkce

InitPad nabízí:

- registraci nebo administrátorem spravované účty;
- osobní a týmové workspaces s rolemi;
- založení projektu ze dvanácti udržovaných šablon;
- import existujícího repozitáře;
- tři pevné pipeline předvolby: `dev → test → prod`, `dev → prod`
  a `prod only`;
- automatický build a test; nasazení do dev jen u předvoleb, které dev mají;
- povýšení stejného ověřeného buildu vždy jen do následujícího stupně;
- Docker targety připojené přes InitPad Agent a kompatibilní SFTP hosting pro
  statické a PHP aplikace;
- bezpečný outbound enrollment, heartbeat a obnovitelné Agent joby bez
  příchozího SSH nebo obecného vzdáleného shellu;
- historii commitů, CI jobů a deployment operací;
- produkční approval, který odděluje změnu policy vlastníkem od review
  prováděného ownerem, adminem nebo maintainerem;
- rollback a bezpečné odstranění deploymentu i projektu.

Self-hosted edice používá vestavěnou Giteu, Gitea Actions a privátní OCI
registry. GitHub varianta umí přihlášení, instalaci GitHub App, založení nebo
import repozitáře a převzetí ověřeného Actions artefaktu. Produkční gateway
režim poskytuje stabilní HTTPS adresu a health-gated přepnutí s rollbackem.
SFTP zůstává kompatibilní cestou pro statické a PHP aplikace na hostingu, kam
nelze nainstalovat Agent; obecný vzdálený SSH runtime platforma neposkytuje.

## Rychlé spuštění

Potřebujete Linux s Dockerem a Compose pluginem, `git`, `curl`, `openssl` a
přístup k internetu (GitHub, Docker Hub). Host má mít alespoň 2 CPU, 6 GiB RAM
a 20 GiB volného místa pro Docker (doporučeno 4 CPU, 8 GiB a 40 GiB);
instalátor kapacitu i volné porty zkontroluje sám. Na Ubuntu 24.04 nejdřív
spusťte `sudo ./prepare-rootless-runner.sh` (instalátor na to upozorní).

Instalujte z posledního podepsaného releasu:

```bash
git clone --branch initpad-v0.2.51 https://github.com/kudrle01/initpad.git initpad
cd initpad/deploy
./install.sh
```

Instalátor se zeptá, jak se k InitPadu bude přistupovat: jen z tohoto
počítače, z lokální sítě přes IP adresu (`--ip`), nebo přes doménu s HTTPS
(`--domain`). Po dokončení vypíše adresy a další kroky, u lokální instalace:

- InitPad: <http://localhost:8080>
- Gitea: <http://gitea.localhost:3001>
- Nápověda: <https://docs.initpad.me>

Na konci instalace skript vypíše instalační token. S ním v InitPadu vytvořte
první účet, který se stane administrátorem instance. Bez tokenu první účet
vytvořit nelze, takže čerstvě spuštěný server nezabere ten, kdo se zaregistruje
první. Další účty ve výchozím režimu `admin-provisioned` zakládá administrátor.

Instalátor vygeneruje lokální secrety, spustí databázi a služby, aplikuje
migrace, nastaví SSO a zaregistruje izolovaný CI runner. Je idempotentní, takže
slouží i pro aktualizaci existující instalace. Současně zvolí auditovaný
Agent release; vzdálený Docker server pak správce připojí jediným příkazem
z **Servers → Add server → Agent**, bez instalace Node.js, `make` nebo
klonování repozitáře na cílový server.

Výchozí object storage je lokální kompatibilní služba určená pro vývoj a
důvěryhodné single-node instalace. Veřejná produkce musí použít samostatně
udržované S3-compatible úložiště; konkrétní provozní hranice popisuje
[deploy/OPERATIONS.md](deploy/OPERATIONS.md#object-storage-produkční-hranice).

První ověření je jednoduché: vytvořte administrátorský účet, založte projekt, otevřete jeho CI
pipeline a počkejte na dev URL. Podrobné nasazení na server, DNS a HTTPS popisuje
[deploy/README.md](deploy/README.md).

## Projektové šablony

| Ekosystém               | Šablony                                            |
| ----------------------- | -------------------------------------------------- |
| JavaScript / TypeScript | Express, NestJS, Next.js, React + Vite, Vue + Vite |
| Python                  | Django, FastAPI, Flask                             |
| PHP                     | PHP, Laravel, Nette, Symfony                       |

Každá šablona obsahuje zamčený aplikační dependency lockfile, Dockerfile,
health endpoint a CI workflow. PHP frameworky mají verzovaný skeleton i
`composer.lock`; framework se negeneruje až během deploymentu.

## Lokální vývoj

Požadavky: Node.js 24 nebo novější (CI a image používají Node 26 LTS z `.node-version`) a Docker.

```bash
npm ci
./infra/dev-setup.sh      # Gitea, PostgreSQL, S3, SFTP cíl a apps/api/.env
npm run dev:api           # API na http://localhost:3000/api
npm run dev:web           # ve druhém terminálu; web na http://localhost:5173
```

`./infra/dev-setup.sh ci` přidá CI runner, `sso` přihlášení do Gitey přes
vývojové API a `down` stack zastaví. Vývojový stack je samostatný Compose
projekt `initpad-dev` s vlastními porty (Gitea 3002) a daty, takže může běžet
vedle instalace z `deploy/`.

## Kontrola změn

```bash
npm run check
npm run check:compose
```

`npm run check` je deterministický offline gate pro každou změnu a totéž
spouští CI u pull requestu: hlídá nechtěné soubory, lokální cesty a tokeny,
osiřelé produkční moduly, sestavení i testy. `npm run check:compose` ověří
self-hosted Compose stack stejně jako CI (`.env.example`, override vydání a
všechny profily) a funguje i na čistém checkoutu. `npm run check:release`
navíc porovná produkční závislosti s aktuální databází zranitelností, a proto
vyžaduje přístup k internetu; CI ho spouští na `main` a každou noc.

Anonymní distribuční hranici vydané platformy lze zopakovat příkazem:

```bash
npm run audit:public-release -- --tag initpad-v0.2.51
npm run audit:public-release -- --tag agent-v0.18.2
```

Změna šablony nebo kontejnerové image navíc spouští samostatný GitHub Actions
gate, který sestaví platformu, vyrenderuje všech dvanáct šablon, ověří jejich
test target, non-root runtime a health endpoint. Lokálně lze stejný test spustit
pro vybrané šablony například přes
`./scripts/test-template-images.sh nette laravel symfony`; stáhne a sestaví
image, takže vyžaduje Docker, síť a dostatek volného místa.

## Důležité omezení

Self-hosted profil je single-node systém určený pro důvěryhodnou organizaci.
Workspace RBAC odděluje data aplikace, ale není bezpečnostní hranicí proti
škodlivému workloadu na sdíleném Docker hostu. Tento profil proto bez další
izolace nevystavujte jako nepřátelský multi-tenant SaaS. Podrobnosti jsou v
[THREAT_MODEL.md](THREAT_MODEL.md).

## Dokumentace

- [Dokumentační rozcestník](docs/README.md) — architektura, provoz, bezpečnost,
  ověřování a vývoj;
- [Instalace](deploy/README.md) — self-hosted a SaaS deployment profily;
- [Provozní runbook](deploy/OPERATIONS.md) — aktualizace, zálohy, obnova a
  řešení problémů;
- [Release readiness](docs/RELEASE_READINESS.md) — ověřený stav a otevřené
  produkční podmínky.

## Autor, licence a přispívání

Projekt zpracovává Jan Kudrlička jako praktickou část diplomové práce na
Vysoké škole ekonomické v Praze. Repozitář slouží jako reprodukovatelný
implementační artefakt; tvrzení o funkčnosti se vztahují ke konkrétním
releaseům a zdokumentovaným acceptance testům.

InitPad je dostupný pod [Apache License 2.0](LICENSE). Postup pro lokální vývoj,
testy a pull requesty je v [CONTRIBUTING.md](CONTRIBUTING.md).
Bezpečnostní problémy se nehlásí veřejným issue; použijte
[SECURITY.md](SECURITY.md). Copyright © 2026 Jan Kudrlička.

# Release readiness a známá omezení

Release baseline tohoto dokumentu je doporučený Agent 0.18.2, odmítnuté
release 0.13.0 a 0.14.0 a nejnovější vydaná platforma `initpad-v0.2.51`.
Agenti 0.18.0, 0.18.1 a 0.18.2 a platformy 0.2.36, 0.2.37, 0.2.38, 0.2.40, 0.2.41, 0.2.42,
0.2.43, 0.2.44, 0.2.45, 0.2.46, 0.2.47, 0.2.48, 0.2.49, 0.2.50 a 0.2.51 prošly anonymním auditem. Platformy 0.2.38 (ADR-187) a 0.2.40 (ADR-188 a aktualizace
závislostí) byly 16. listopadu 2026 povýšeny na stable bez živé acceptance
aktualizace; kandidát 0.2.39 nebyl povýšen a nahrazuje ho 0.2.40. Platforma
0.2.41 (brandované HTML šablony transakčních e-mailů) byla 17. listopadu 2026
povýšena na stable rovněž bez živé acceptance aktualizace. Platforma 0.2.42
(ADR-189: týmové workspace s GitHub organizacemi, převod chyb GitHubu na
502/503/504, oprava zranitelnosti Next.js v šabloně) byla 17. listopadu 2026
povýšena na stable také bez živé acceptance aktualizace; v SaaS vyžaduje
oprávnění GitHub App `Members: Read and write`. Platforma 0.2.43 (připojení GitHubu
v nastavení workspace, oprava obnovy organizační instalace v týmu a mazání
projektu bez repozitáře) byla 17. listopadu 2026 povýšena na stable bez živé
acceptance aktualizace; GitHub App potřebuje zapnuté `Redirect on update`. Platformy 0.2.44
(odpojení GitHub účtu nebo organizace z workspace podle ADR-189, automatický
první build po importu, stav odstraňování nasazení) a 0.2.45 (první ověřený build
projektu jen s produkcí, zalogovaný důvod odmítnutého artefaktu z CI) byly 17. listopadu 2026 povýšeny na stable bez živé acceptance aktualizace. Platforma 0.2.46
(opakované převzetí čerstvého artefaktu z GitHubu, stav rerunu spuštěného na
GitHubu, tlačítko pro rerun neúspěšných úloh commitu) byla povýšena tentýž den,
také bez živé acceptance. Platforma 0.2.47 (všechny joby workflow `ci.yml`
a kroky každého jobu u commitu) byla povýšena 17. listopadu 2026, rovněž bez
živé acceptance. Platforma 0.2.48 (ADR-190 a ADR-191 s Agentem 0.18.0) byla povýšena 22. listopadu 2026, rovněž bez živé acceptance. Platforma 0.2.49 (čitelné podtržení adresy prostředí v kartách) byla povýšena tentýž den, také bez živé acceptance. Platforma 0.2.50 (bezpečnostní vydání: Node.js 26.15.1 kvůli CVE-2026-143945, opravené npm závislosti a šablony) byla povýšena 20. prosince 2026 spolu s Agentem 0.18.1, oba bez živé acceptance. Platforma 0.2.51 (bezpečnostní vydání: opravené npm závislosti platformy a šablony NestJS, Django, Laravel, Nette a Symfony) byla povýšena 2. ledna 2027, rovněž bez živé acceptance. Dne 14. listopadu 2026 prošly v lokálním Dockeru živou candidate acceptance
aktualizace z 0.2.35 tlačítkem **Install update**: `initpad-v0.2.36` za 38 s se
zachováním dat, identit a workloadů (`after-success` i health-gated
`fault-rollback`) a `initpad-v0.2.37` za 37 s, po které vestavěný Docker nasadí
dev bez úpravy `.env` a porty publikuje jen na loopback a host-gateway. Čistá
instalace 0.2.37 nasadí dev hned. Oba releasy byly bez přestavění povýšeny na
stable a znovu prošly anonymním auditem veřejného releasu. Na samostatném hostu naposledy prošla
živá acceptance platforma `initpad-v0.2.24` (6. listopadu 2026). Agent 0.18.0
byl 22. listopadu 2026 ověřen v lokálním Docker labu (přímý port nasazení si udržel URL, 132 sond za 27 s bez chyby, migrace z revize 0.17 s jednorázovou mezerou asi 3 s), živá acceptance na hostu zatím neproběhla. Agent 0.18.1 (20. prosince 2026) je bezpečnostní vydání s Node.js 26.15.1 (CVE-2026-143945) bez jiné změny zdrojového kódu Agenta; v Docker labu samostatně ověřen nebyl. Agent 0.18.2 (2. ledna 2027) je bezpečnostní vydání s opravenými produkčními npm závislostmi bez jiné změny zdrojového kódu Agenta; byl povýšen bez ověření v Docker labu i bez živé acceptance. Platforma 0.2.51 ještě distribuuje Agenta 0.18.1, dvojici 0.18.2 zahrne až další release platformy. Recovery bootstrap z 0.2.9 byl naposledy živě ověřen na 0.2.10.
Dokument současně sleduje novější změny na `main`; ty nejsou automaticky
součástí digest-pinned image 0.2.24. Proto níže výslovně odděluje vydaný a živě ověřený self-hosted
profil od post-release mechanismů, které mají automatizované testy, ale teprve
čekají na živý SaaS staging důkaz.

## Co je připravené

- Self-hosted instalace na jednom důvěryhodném hostu včetně Gitey, CI,
  databáze, artifact storage a zálohy/obnovy. Čistá instalace, skutečný
  reboot a destruktivní restore drill prošly na disposable Ubuntu VM.
- Workspace RBAC, role synchronizované do SCM a automatizovaná dvou-workspace
  isolation matice. Živý multi-user scénář navíc ověřil auditní cursor
  stránkování a snapshoty, cizí `404`, owner-only production policy,
  oddělené review i výslovný maintainer self-review.
- Dvanáct verzovaných šablon včetně Laravelu, Nette a Symfony.
- Immutable build artifact a promotion stejného digestu přes prostředí.
- Produkční approval, rollback, audit a bezpečné dialogy destruktivních akcí.
- Outbound Agent protokol s enrollmentem, rotací credentials, lease fencingem,
  diagnostikou, resource limity a stabilní gateway routou.
- Reprodukovatelná repository gate, immutable container references a
  podepsané multiarch vydání Agenta 0.14.3 s runtime probem výsledné image,
  živým identity-preserving updatem, skutečným rebootem, migrací URL a
  ověřeným automatickým rollbackem.
- Podepsaný platformní release bundle, oddělený Supervisor, ověřený backup,
  postupný health-gated cutover a image rollback pro self-hosted instalaci.
- Strukturované redigované logy a korelace request → operation → Agent job
  → workload.
- PostgreSQL-backed per-IP a per-account rate limit sdílený všemi API
  replikami bez ukládání zdrojových identit.
- Finální repository, dependency, maintainability, responsive a accessibility
  audit. Vedle produkčních buildů a automatizované sady prošly 1. října
  2026 ownerovi dostupné obrazovky živým průchodem při 390 × 844 px bez
  horizontálního přetečení, chybějícího hlavního nadpisu nebo nepopsaného
  viditelného ovladače. Mobilní navigace i formuláře zůstaly ovladatelné.
  Nové advisory z 2. října oddělilo Tailwind tooling od runtime grafu;
  transitivní `http-cache-semantics` bylo následně aktualizováno na opravenou
  verzi 4.3.0 a produkční dependency audit už nemá žádnou výjimku.
  Advisory z 25. října pro `body-parser`, `multer`, `nodemailer`,
  `ip-address` a v šablonách také `fast-uri` a kritické RCE v Next.js opravily
  kompatibilní verze v rámci stávajících major řad, opět bez výjimky. Oprava
  je na `main` a není součástí image 0.2.19, které obsahují i šablony.

### Implementováno na `main` po releasu 0.2.10

Následující mechanismy prošly automatizovanými testy, ale nejsou součástí
veřejných image 0.2.10 a samy o sobě nejsou živým SaaS staging důkazem:

- PostgreSQL-backed GitHub OAuth state a interní OIDC granty. Náhodné
  browserové hodnoty, authorization codes ani bearer tokeny se neukládají
  v plaintextu; jednorázové hodnoty se spotřebují atomicky napříč API
  replikami a přežijí restart procesu.
- Workspace-wide capacity admission pro projekty, členy, targety, souběžné
  operace a artifact storage.
- Šifrovaný transakční SMTP outbox.
- Leader, deployment execution a artifact ingestion leases s generačním
  fencingem.
- Samostatný SaaS runtime contract, read-only secret-file rozhraní a OTLP
  traces/metrics export boundary.

## Blokátory veřejného SaaS

Veřejný SaaS zatím není release profil. Před připojením nedůvěryhodných
zákazníků musí být hotové alespoň:

1. nasadit a provozně ověřit připravený samostatný SaaS profil bez vestavěné
   Gitey a lokálního object storu nad konkrétními externími službami; připravený
   live acceptance musí projít včetně konzistentního DB + bucket restore;
2. živé end-to-end ověření GitHub OAuth, GitHub App instalace, osobního i
   organizačního repozitáře, Actions artifactu, rename/suspend/uninstall;
3. napojit připravené read-only secret-file rozhraní na konkrétní externí
   secret manager a ověřit rotaci produkčních credentials;
4. edge connection/volumetric ochrana a ověřená proxy topologie; aplikační
   distribuovaný limiter není náhradou WAF nebo DDoS ochrany;
5. nakonfigurovat a provozně ověřit konkrétní SMTP provider, doručitelnost,
   retry/alert a rotaci file-backed hesla; transakční outbox i dvoufázový
   outage acceptance jsou připravené (ADR-123, ADR-124), ale živý drill chybí;
6. egress firewall odpovídající aplikační SSRF/DNS-rebinding policy;
7. napojit připravený OTLP traces/metrics exporter a JSON stdout na konkrétní
   collector/backend, poté živě ověřit definovanou retenci, přístupové role,
   alerty a incident runbook z `docs/OBSERVABILITY.md` (ADR-130);
8. spustit připravený omezený load test na SaaS stagingu; background lifecycle,
   operation-backed deployment/start/stop/remove i GitHub/Gitea artifact
   publication už vlastní lease (ADR-125, ADR-126, ADR-128, ADR-129);
9. nezávislé uživatelské a provozní ověření release kandidáta.

## Známá provozní omezení

### Self-hosted není hostile multi-tenancy

Workspace oprávnění chrání data a operace, ale projekty na jednom Docker
daemonu sdílejí kernel hosta. Nedůvěryhodné týmy odděl samostatným hostem,
VM nebo silnějším sandboxem. InitPad dnes neprovisionuje Kubernetes namespace
ani microVM.

### Active-active mutace vyžadují staging důkaz

Periodický retention, environment expiry a startup reconciliation volí jediného
leadera atomickým PostgreSQL lease s generačním takeoverem. Operation-backed
deployment/start/stop/remove i GitHub/Gitea artifact publication mají vlastní
obnovovaný lease a fenced terminální publikaci; leader recovery opakuje v každém
minutovém maintenance cyklu. Kódová mutační hranice je připravená pro více
replik, ale active-active tvrzení vznikne až po load/failover testu na skutečné
SaaS staging topologii s externí databází a object storem.

### Vestavěný object store je pouze důvěryhodný profil

Připnutý SeaweedFS image (ADR-163) zajišťuje reprodukovatelnost lokální instalace,
ale není doporučenou veřejnou produkční hranicí. Produkce musí použít
samostatně udržované privátní S3-compatible úložiště a nacvičenou obnovu.

### Agenty 0.13.0 a 0.14.0 byly při runtime acceptance odmítnuty

Release [`agent-v0.14.0`](https://github.com/kudrle01/initpad/releases/tag/agent-v0.14.0)
vznikl z commitu `9a5cf51a009a0d492abbeb945ed8a164567ed35f` a obsahuje
image
`ghcr.io/kudrle01/initpad-agent@sha256:833363e31a724d1faf228ab64bc871a3641fb112d0ac69f8f982f2b75120caf1`
pro `linux/amd64` a `linux/arm64`. Release workflow ověřil Cosign podpis image
i všech stažitelných souborů; následná lokální kontrola manifestu a jeho GitHub
checksumu prošla. Nezávislý anonymní audit ověřil přesnou Sigstore
workflow identitu, záznam v transparentním logu, shodný OCI digest i obě
cílové platformy. Tag chrání aktivní ruleset před vytvořením, změnou nebo
smazáním bez výjimky release správce.

Stejnou vadu obsahuje starší podepsaný release `agent-v0.13.0`: jeho image
rovněž nekopíroval produkční `node_modules`. Distribuční integrita obou verzí
tedy byla v pořádku, ale runtime preflight nemohl načíst balíček `sigstore`.
Instalátor chybu v obou případech zachytil před odstavením stávajícího
Agenta; identita a workloady zůstaly beze změny. Release katalog obě verze
explicitně vynechává. Oprava 0.14.1 přidala produkční dependency
stage a povinný CLI smoke test sestaveného image v běžném i release workflow.
Podepsaná multiarch image
`ghcr.io/kudrle01/initpad-agent@sha256:08b7829c02a06d343b825557df2e79abf2d6a745c591b6ae523a0605942948a9`
prošla 20. září 2026 runtime probem i nezávislým anonymním distribučním
auditem. Podepsaná image 0.14.2 se stejnou opravou prošla 21. září 2026
anonymním auditem release assets, runtime probe i multiarch OCI indexu.
Na samostatném Linux hostu poté prošel živý update `0.14.1 → 0.14.2` se
zachováním identity a workloadů; fault-injected selhání replacement instance
obnovilo 0.14.1 a následný čistý pokus připojil 0.14.2. Veřejný release
0.14.3 z commitu
`c596b4bf43f209ea5a632df5dd9fe6fbdd85917c` prošel 27. září 2026 anonymním
auditem podpisů, release assets a OCI indexu pro `linux/amd64` a `linux/arm64`.
Dne 1. října 2026 na samostatném Linux hostu prošel skutečný reboot se
stejným kontejnerem, identitou a workloady, migrace na dosažitelnou druhou URL,
odmítnutí nedostupné URL s rollbackem a návrat na původní endpoint. Verze
0.14.3 byla proto tehdy doporučeným releasem; aktuálně doporučený Agent uvádí
úvod tohoto dokumentu. Budoucí Agent i platformní
tagy začínají jako GitHub prerelease; běžné `stable` katalogy je ignorují a
testovací control plane je musí explicitně povolit příslušným kanálem
`candidate`.
Reprodukovatelný postup zůstává v clean-host runbooku
[`apps/agent/ACCEPTANCE.md`](../apps/agent/ACCEPTANCE.md); vydávací proces
popisuje [`apps/agent/RELEASING.md`](../apps/agent/RELEASING.md).
Digest a release verze se konfigurují jako jedna povinná dvojice z podepsaného
manifestu; API neúplnou nebo nestabilní verzi při startu odmítne.

### Platformní release mechanismus prošel čistými živými updaty

Workflow `initpad-v*` lokálně prochází release gate a vytváří tři podepsané
multiarch images, SBOM, provenance, Compose descriptor, checksums a recovery
instalátor. Admin UI přijímá jen novější ověřenou verzi a Supervisor před
přepnutím ověří PostgreSQL dump i readiness každé komponenty. Tag
GitHub repozitář, release assets i GHCR packages `initpad-api`, `initpad-web`
a `initpad-supervisor` jsou veřejně čitelné. Anonymní audit release 0.2.1
i 0.2.2 ověřil Sigstore identity manifestu a checksumů, SHA-256 vazby i
OCI indexy pro `linux/amd64` a `linux/arm64`. Dne 21. září 2026 prošly na
disposable Ubuntu VM čisté updaty `0.2.0 → 0.2.1` a `0.2.1 → 0.2.2`:
skončily na podepsaném release a zachovaly identity v databázi i přesnou
lokální sadu managed workloadů (`workloads=0` na control-plane VM).
Zachování aktivního externího Agent workloadu se ověří v navazujícím
drillu. Acceptance odhalila chybějící source image záznam, root-owned release
descriptor a pozorovatele závislého na descriptoru během cutoveru; všechny tři
vady mají regresní ochranu ve veřejném release 0.2.4. Jeho anonymní audit
dne 22. září 2026 potvrdil veřejnou dostupnost, Sigstore podpisy a OCI
indexy pro `linux/amd64` i `linux/arm64`. Kandidát 0.2.3 nebyl
publikován, protože emulovaný ARM64 Node proces release buildu skončil
`SIGILL` před vytvořením multiarch manifestu; 0.2.4 používá pro amd64 i
arm64 nativní GitHub-hosted runnery. Fault-injected candidate API se při
`0.2.2 → 0.2.4` správně vrátil na předchozí release se zachováním dat.
Následná čistá aktualizace skončila na podepsaném `0.2.4` a
`after-success` potvrdil stejné identity, workload snapshot i tři immutable
image reference. Krátká nedostupnost browserového spojení během výměny
API/web odpovídá dokumentovanému single-node omezení.
Reboot po API cutoveru nejprve odhalil, že Supervisor s odebranými
capabilities nemůže přímo číst operátorem vlastněný descriptor `0600`.
Release 0.2.5 proto přesunul obnovu do jednorázového helperu s
`DAC_OVERRIDE`. Živý reboot gate ale následně odhalil `EPERM` v `copyFile`:
původní descriptor zůstal bezpečně zachovaný, ale nebyl vrácen na aktivní
cestu. Verze 0.2.5 je proto runtime-revokovaná. Oprava 0.2.6 používá
atomický `rename` v jednom adresáři a chybějící rollback artefakt již nikdy
nezpůsobí odstranění aktivního descriptoru; reboot gate se opakuje z
baseline 0.2.4.
Veřejný release 0.2.6 dne 22. září 2026 prošel anonymní kontrolou
podpisů a obou architektur. Na disposable Ubuntu VM pak přechod z 0.2.4
prošel vadným candidate rollbackem, restartem hosta po startu candidate
Supervisoru i závěrečnou čistou aktualizací. `after-success` potvrdil
stejné databázové identity, managed workload snapshot a tři immutable
release reference. Osiřelý lock z předchozího neúspěšného 0.2.5 pokusu
zablokoval první helper ještě před spuštěním; acceptance proto nově
odmítne uložit baseline, pokud lock existuje bez běžícího helperu.
Krátké 502 během výměny API/web je očekávané omezení
single-node profilu, nikoli výpadek projektových workloadů. Docker socket Supervisoru je
root-equivalent oprávnění, nikoli rootless sandbox.

Veřejný podepsaný release 0.2.7 dne 23. září 2026 prošel anonymní
kontrolou obou architektur a čistým UI updatem z 0.2.6. `after-success`
potvrdil zachování databázových identit, dat, managed workload snapshotu
a tří immutable release referencí. Rozsáhlý fault/reboot gate zůstává
doložený na bezprostředně předchozí opravě 0.2.6.

Veřejný podepsaný release 0.2.8 dne 24. září 2026 prošel anonymní
kontrolou podpisů a OCI indexů pro `linux/amd64` a `linux/arm64` a čistým
UI updatem z 0.2.7. Následný živý multi-user test na self-hosted VM vytvořil
z Gitea buildu trvalý OCI artefakt, nasadil totožný SHA-256 digest do dev a
testu a po žádosti membera a schválení jiným oprávněným reviewerem také do produkce.
Produkční statická aplikace byla po dokončení dostupná na publikované URL.

Veřejný podepsaný release 0.2.9 dne 27. září 2026 prošel anonymní kontrolou
podpisů a multiarch OCI indexů a čistým UI updatem z 0.2.8. Databázová migrace
zavedla case-insensitive unikátní identity bez změny uloženého zobrazení;
živé přihlášení stejného účtu s náhodnou velikostí písmen potvrdilo nový
kontrakt. Navazující acceptance ověřila tři pevné pipeline předvolby,
oddělené produkční review a nezměněný build-once digest.

Release 0.2.10 dne 1. října 2026 poprvé vstoupil do distribuce jako GitHub
prerelease. Candidate audit ověřil podpisy, veřejné assets a multiarch OCI
indexy ještě před instalací. Protože 0.2.9 candidate katalog neznal, disposable
VM použila jednorázově podepsaný recovery instalátor. První pokus po úplné
záloze skončil timeoutem GHCR před cutoverem a bezpečně obnovil zdravou
0.2.9; opakování po dokončení image pullu uspělo. Acceptance
`platform-update-bootstrap` potvrdila stejné databázové identity, managed
workload snapshot a tři immutable image reference. Beze změny tagu, assetů
nebo digestů byl candidate povýšen na stable, anonymní audit se zopakoval a
VM se vrátila na `stable` kanál jako zdravý signed release 0.2.10.

Anonymní distribuční kontrolu lze kdykoli zopakovat bez GitHub credentials:

```bash
npm run audit:public-release -- --tag initpad-v0.2.2
npm run audit:public-release -- --tag initpad-v0.2.4
npm run audit:public-release -- --tag initpad-v0.2.6
npm run audit:public-release -- --tag initpad-v0.2.7
npm run audit:public-release -- --tag initpad-v0.2.8
npm run audit:public-release -- --tag initpad-v0.2.9
npm run audit:public-release -- --tag initpad-v0.2.10
npm run audit:public-release -- --tag initpad-v0.2.23
npm run audit:public-release -- --tag initpad-v0.2.24
npm run audit:public-release -- --tag initpad-v0.2.29
npm run audit:public-release -- --tag initpad-v0.2.30
npm run audit:public-release -- --tag initpad-v0.2.31
npm run audit:public-release -- --tag initpad-v0.2.32
npm run audit:public-release -- --tag initpad-v0.2.33
npm run audit:public-release -- --tag initpad-v0.2.37
npm run audit:public-release -- --tag initpad-v0.2.38
npm run audit:public-release -- --tag initpad-v0.2.40
npm run audit:public-release -- --tag initpad-v0.2.41
npm run audit:public-release -- --tag initpad-v0.2.42
npm run audit:public-release -- --tag initpad-v0.2.43
npm run audit:public-release -- --tag initpad-v0.2.44
npm run audit:public-release -- --tag initpad-v0.2.45
npm run audit:public-release -- --tag initpad-v0.2.46
npm run audit:public-release -- --tag initpad-v0.2.51
npm run audit:public-release -- --tag agent-v0.14.2
npm run audit:public-release -- --tag agent-v0.14.3
npm run audit:public-release -- --tag agent-v0.18.2
```

Audit odmítne soukromý repozitář, neúplné nebo nedostupné assets, chybné
Sigstore identity a OCI digesty i image bez `linux/amd64` a `linux/arm64`.

### E-mail provider je provozní závislost

InitPad umí doručit ověření, reset hesla a aktivaci přes SMTP z trvalého
šifrovaného outboxu. Self-hosted bez SMTP zobrazí oprávněnému uživateli
jednorázový ověřovací nebo aktivační odkaz; reset hesla bez providera nic
neprozradí a správce vydá dočasné heslo. SaaS bez kompletní SMTP konfigurace
nestartuje. Repozitář ale negarantuje reputaci domény, SPF/DKIM/DMARC ani
doručitelnost konkrétního providera; ty patří do staging acceptance.

### Observability končí strukturovaným logem

Correlation ID umožňuje dohledat celý deployment, ale repozitář neinstaluje
centrální collector, dashboard ani paging. Self-hosted provozovatel si volí
vlastní log stack; SaaS musí před spuštěním stanovit retenci a přístup.

### SFTP nemá stejné garance jako Agent

SFTP zůstává kompatibilní cestou pro školní a sdílený PHP/static hosting,
kde nelze instalovat Agenta. Oprávnění souborů a vlastnictví runtime cache
určuje cizí server. InitPad používá release adresáře, karanténu a pravdivý
cleanup debt, ale administrátorský zásah hostingu může být stále nutný.

### SFTP hosting dostupný jen přes školní VPN

Veřejný SaaS nenasadí na SFTP server, který je dostupný pouze ze školní VPN,
typicky ESO (ADR-157). SFTP spojení navazuje control plane a smí mířit jen na
veřejné adresy (ADR-100). Takové servery obslouží self-hosted edice, jejíž
hostitel VPN trasu má. Docker targetů za VPN nebo NATem se omezení netýká,
protože Agent navazuje jen odchozí spojení.

### Veřejný hostname není DNS provisioning

Managed gateway rezervuje a obsluhuje stabilní hostname, nevlastní ale
registraci domény ani veřejný DNS. Provozovatel musí připravit wildcard DNS,
TLS a firewall. Lokální `.test` profil je acceptance lab, ne produkční DNS.

## Kritéria release kandidáta

Self-hosted release kandidát lze označit až tehdy, když:

- `npm ci && npm run check:release` projde z čistého checkoutu;
- Compose config projde pro použité profily a všechny služby jsou healthy;
- relevantní container/template image workflow je zelený;
- migrace proběhne nad kopií reálné databáze a obnova poslední zálohy je
  nacvičená na jednorázovém hostu;
- dva workspace projdou isolation acceptance;
- Agent release projde ověřením podpisu a živým lifecycle testem;
- platform release projde anonymním GHCR pull testem, recovery bootstrapem,
  následným UI updatem, rollbackem a restartem hosta uprostřed operace;
- známá omezení jsou uvedena v release notes a provozovatel je přijme.

Control-plane preflight, stav služeb, restart policy, změnu Linux boot ID,
zachování kontejnerů a strukturu backupu ověřuje nedestruktivní
[`self-hosted-check.sh`](../deploy/self-hosted-check.sh). Jeho lokální PASS
záznam není náhradou ručního multi-user scénáře ani samostatného Agent hostu.

Pro nezávislý test použij [`EVALUATION.md`](./EVALUATION.md). Detailní
self-hosted acceptance je v
[`deploy/SELF_HOSTED_ACCEPTANCE.md`](../deploy/SELF_HOSTED_ACCEPTANCE.md).

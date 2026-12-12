# Projekty a technická praxe

[Hana Dočekalová](README.md) · [English](README.en.md) · [Doprovodné PDF](Hana_Docekalova_portfolio.pdf) · [Napište mi](mailto:h.docekalova@docky.cz)

**Kam jít podle toho, co vás zajímá**

- **AI a automatizace** · [Jak vedu vývoj s agenty](pripady/ai.md) → [Kontrola simulovaného výstupu AI](https://github.com/DockyH/kalkulacka-zaloh-demo/blob/main/automatizace/README.md) → [Automatizované vydání](pripady/web.md)
- **Návrh řešení** · [Docházka](https://github.com/DockyH/dochazka-pro-mzdy) → [Přepravní doklady](https://github.com/DockyH/prepravni-doklady) → [Dog Health](pripady/dog-health.md)
- **Kód a provoz** · [Původní Python](pripady/python.md) → [Linux a Windows](https://github.com/DockyH/linux-server-case-study) → [Zálohy a zkouška obnovy](pripady/zazemi.md)

## Hlavní projekty

### 01 · Docházka pro mzdové podklady

**Interní systém používaný v praxi · samostatné veřejné demo s fiktivními daty**

Od plánování směn jsem se dostala k návrhu osobního portálu, pravidel pro různé úvazky a dvou výstupů v Excelu. Podklady se několik měsíců používaly při zpracování mezd. Na modelovém příkladu ukazuji, jak odlišit dvojí záznam téže události od dvou různých událostí.

[Studie a offline aplikace](https://github.com/DockyH/dochazka-pro-mzdy) · [Vzorový sešit](https://github.com/DockyH/dochazka-pro-mzdy/blob/main/ukazky/Dochazka-A01.xlsx) · [Rozbor nesouladu ve výkazu](pripady/hlaseni.md)

### 02 · Energie od vstupních údajů po výši zálohy

**Pracovní kalkulačky používané kolegy · navazující vlastní aplikace · omezené veřejné demo**

Práci s cenou energie, distribucí a stálými platbami jsem převedla do formuláře s rozpadem nákladů. V současném řešení je výpočet v TypeScriptu oddělený od rozhraní v Reactu. Veřejná verze zpřístupňuje pouze vybrané sazby a pásma.

[Živá kalkulačka](https://www.docky.cz/demo/kalkulacka-energii/) · [Co se používalo v práci](https://github.com/DockyH/kalkulacka-zaloh-demo) · [Kontrola údajů z AI](https://github.com/DockyH/kalkulacka-zaloh-demo/blob/main/automatizace/README.md)

### 03 · Dog Health

**Vlastní produkt AmiHaTech ve vývoji · interní verze pro Android**

Rozhoduji o tom, jak má aplikace spojovat záznamy majitele se zprávami z ordinace. Propojuji požadavky na mobilní rozhraní, API, databázi a uchování originálů. Na telefonu jsem ověřila historii a graf hmotnosti. U importu řeším potvrzení správného profilu i data.

[Moje produktová rozhodnutí](pripady/dog-health.md) · [Skutečné rozhraní a návrh importu](https://github.com/DockyH/amihatech/blob/main/produkty/dog-health.md) · [Obnova dokumentů](pripady/zazemi.md)

### 04 · DogTrip Česko

**Nová webová aplikace ve vývoji · soukromá zkouška verze 4.1 RC2**

Krátký výlet může zhatit i pár schodů. Proto má být informace o překážkách vidět při výběru. Řešila jsem také návrat na předchozí výběr, opakované uložení a použití bez připojení. Dřívější letní plánovač v Macaly patří k historii projektu.

[Od připomínky k chování aplikace](pripady/dogtrip.md) · [Příklad výběru okruhu](https://github.com/DockyH/amihatech/blob/main/produkty/dogtrip.md)

### 05 · docky.cz a automatizace vydání

**Veřejný web v provozu · sestavení a nasazení přes GitHub Actions**

Na webu kombinuji portfolio, odborný blog a demo vyvíjené zvlášť. Při změně článku musí zůstat funkční i kalkulačka. Vydání spojuje konkrétní verze obou projektů a před zápisem zálohuje soubory.

[Živý web](https://www.docky.cz/) · [Nasazení a návrat](pripady/web.md) · [Rozdíl mezi obnovou souborů a databáze](pripady/zazemi.md)

### 06 · Přepravní doklady z telefonu

**Anonymizovaný funkční prototyp v testovacím prostředí**

Rozdělila jsem příjem dokumentu na práci řidiče a kanceláře. Přijetí originálu a výsledek záložního kopírování potřebují vlastní stav. Součástí studie je nový spustitelný model opakovaného odeslání v Pythonu a SQLite.

[Studie a scénáře](https://github.com/DockyH/prepravni-doklady) · [Kód modelu](https://github.com/DockyH/prepravni-doklady/blob/main/potvrzeni.py)

## Další práce a technické zkušenosti

**[Python · správce úkolů](pripady/python.md)** — Vlastní program z kurzu, březen 2025. Smyčka, vstupy, seznam slovníků, výpis a bezpečný výběr položky podle pořadí.

**[Výkup přetoků z fotovoltaiky](pripady/energie.md)** — Historický webový nástroj. Příjem z dodané elektřiny a součet měsíčních poplatků vysvětlují, proč může výsledek přejít z plusu do minusu.

**[Odhad smluvní pokuty](pripady/energie.md)** — Historický webový nástroj. Datum, zbývající spotřeba a rozdílné vstupy pro domácnost a firmu. Odkaz na původní výpočet je ve studii.

**Starší kalkulačka záloh a samostatná HTML evidence docházky** — První jednoúčelové verze. [Současná kalkulačka](https://www.docky.cz/projekty/kalkulacka-energii) a [studie interního systému](https://github.com/DockyH/dochazka-pro-mzdy/blob/main/Pripadova-studie.md) ukazují, co obnáší práce s více vstupy a rolemi. Starší evidence je samostatný projekt.

**[Linux, Windows a síť](https://github.com/DockyH/linux-server-case-study)** — Dokončený projekt ENGETO. Ve VirtualBoxu jsem zprovoznila Ubuntu Server, přístup klíčem přes SSH a Apache s PHP. Z Windows jsem rozlišila dostupnost stroje od správné odpovědi webu. [Šest snímků z projektu](https://www.docky.cz/projekty/linux-server)

**[AmiHaTech a technické zázemí](pripady/zazemi.md)** — Průběžná správa vlastních projektů. Pro web, databázi a přílohy řeším různé podmínky obnovy. [Pohled na produkty](https://github.com/DockyH/amihatech)

**[Práce s AI agenty](pripady/ai.md)** — Rozdělení práce mezi návrh, implementaci a nezávislou kontrolu. U pravidelné kontroly webu určuji, které odchylky mají vést k upozornění.

**Service Desk L1 a energetický backoffice** — Zkušenost z pracovního provozu. V Jiře jsem evidovala požadavky a předávala incidenty. Při návrhu nástrojů si hlídám, co musí další člověk z podkladů poznat, aby mohl pokračovat. [Příklad technického předání](pripady/hlaseni.md)

## Jak vysvětluji technická témata

- [Jak pracuji s AI agenty](https://www.docky.cz/blog/openai-dots-kdyz-ai-prestane-cekat-na-zadani) · Kdy je automatické upozornění užitečné a kdy přijde pozdě.
- [Co se při výpadku cloudové služby dá zjistit](https://www.docky.cz/blog/microsoft-nefunguje-zavolejte-nasemu-ajtakovi) · Diagnostika, závislosti a obnova.
- [Když deset není deset](https://www.docky.cz/blog/kdyz-deset-neni-deset) · Jak souvisí číselné soustavy s adresami a oprávněními.

## Vzdělání a praxe v kurzech

V průběhu roku 2025 jsem při studiu Pythonu sama psala programy. Absolvovala jsem také kurzy ENGETO **Junior Tester** (25. 7. 2025), **AI Masterclass** (21. 1. 2026) a **Junior Linux Administrator** (26. 1. 2026). [Cesta do IT a certifikáty](https://www.docky.cz/#journey)

[Zpět na profil](README.md) · [Kontakt](mailto:h.docekalova@docky.cz)

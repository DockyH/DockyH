# Hana Dočekalová

**Vývoj aplikací s AI a automatizace procesů**  
[Katalog projektů](katalog.md) · [Portfolio v PDF](Hana_Docekalova_portfolio.pdf) · [English](README.en.md) · [Kontakt](mailto:h.docekalova@docky.cz)

Pod značkou [AmiHaTech](https://github.com/DockyH/amihatech) vyvíjím webové a mobilní aplikace. Navrhuji, jak má práce v aplikaci probíhat, s [Codexem a dalšími AI agenty](pripady/ai.md) řeším implementaci a přes GitHub Actions automatizuji vydávání webu. **O podobě řešení a jeho nasazení rozhoduji já.**

V kurzu [Pythonu](pripady/python.md) jsem programy psala sama. V energetice jsem si pro práci se zálohami navrhla kalkulačky, které začali používat i kolegové. Výstupy z docházky, kterou jsem navrhla pro tým, několik měsíců sloužily jako podklady pro zpracování mezd.

## Tři rozhodnutí z mých projektů

### Co se má stát, když se dva záznamy překrývají?

V [Docházce](https://github.com/DockyH/dochazka-pro-mzdy) jsem propojila plán týmu, skutečně odpracovaný čas a export do Excelu. Návštěvu lékaře zapsanou dvakrát potřebuji sloučit. Práci a absenci ve stejném dni potřebuji zachovat obě.

[![Modelová šestihodinová směna v novém demu. Po ověření zápisu zůstávají dvě hodiny práce a čtyři hodiny OČR.](obrazky/smena.png)](https://github.com/DockyH/dochazka-pro-mzdy)

### Které údaje může převzít automat?

Pokud by AI přečetla měsíční spotřebu plynu jako roční, do výpočtu by vstoupila jen dvanáctina správné hodnoty. [Samostatná interaktivní ukázka](https://github.com/DockyH/kalkulacka-zaloh-demo/blob/main/automatizace/README.md) předvádí, kdy lze údaj předat dál a kdy se vrátit k podkladu. Odpovědi modelu jsou simulované. [Živá kalkulačka](https://www.docky.cz/demo/kalkulacka-energii/) pracuje s ručně zadanými údaji.

### Co se spustí po schválení vydání?

Na [docky.cz](https://www.docky.cz/) vydávám web společně s vybranou verzí kalkulačky. Vydání spouštím ručně. GitHub Actions zajistí sestavení, kontroly, zálohu a nasazení. Od 17. září do 3. prosince 2026 uspělo všech 18 doložených produkčních běhů. Pro pravidelnou kontrolu dostupnosti a odkazů využívám naplánovanou úlohu v ChatGPT. [Jak vydání funguje](pripady/web.md)

## Kód, produkty a infrastruktura

- [Můj původní Python](pripady/python.md) · správce úkolů z roku 2025 s odkazem přímo do kódu.
- [Dog Health](pripady/dog-health.md) · mobilní aplikace, API a práce s dokumenty mezi zařízeními.
- [DogTrip Česko](pripady/dogtrip.md) · výběr trasy a dostupnost výletu bez připojení.
- [Přepravní doklady](https://github.com/DockyH/prepravni-doklady) · jak přijmout snímek jednou i při opakovaném odeslání.
- [Linux a sítě](https://github.com/DockyH/linux-server-case-study) · Ubuntu Server, SSH a web ověřený z Windows.
- [Jak vedu vývoj s AI](pripady/ai.md) · od zadání pro agenta po rozhodnutí o vydání.

**[Celý katalog projektů a technické praxe](katalog.md)** · [Zálohy a obnova](pripady/zazemi.md)

Hledám práci, kde můžu s lidmi z provozu navrhovat a zavádět aplikace, automatizovat opakované úkoly a podílet se na technickém provozu řešení.

[h.docekalova@docky.cz](mailto:h.docekalova@docky.cz) · [docky.cz](https://www.docky.cz/) · [AmiHaTech](https://github.com/DockyH/amihatech)

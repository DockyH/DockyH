# Projekty Hany Dočekalové

[Profil](README.md) · [Portfolio v PDF](Hana_Docekalova_portfolio.pdf) · [AmiHaTech](https://github.com/DockyH/amihatech) · [Kontakt](mailto:h.docekalova@docky.cz)

## Vybrané projekty

### Dog Health

Vlajková aplikace AmiHaTech pro dlouhodobou péči o psy. Propojuji v ní sledování příznaků, vývoj měřených hodnot, léčbu a výsledky vyšetření. K porovnání období slouží grafy a analýza dat. Součástí návrhu je rozpoznávání údajů z veterinárních zpráv, plán péče s připomínkami v kalendáři telefonu, práce bez připojení a sdílení s rodinou, veterinářem nebo člověkem, který psa hlídá.

**Mobilní aplikace ve vývoji** · React Native, Expo, TypeScript, Next.js, PostgreSQL  
[Ukázky rozhraní](https://github.com/DockyH/amihatech/blob/main/produkty/dog-health.md) · [Návrh a kontrola výsledku](pripady/dog-health.md) · [Zálohy a zkouška obnovy](pripady/zazemi.md)

### Linux a správa webového serveru

V rámci Linux Akademie jsem ve VirtualBoxu nastavila Ubuntu Server, přístup přes SSH a webový server Apache s PHP. Z Windows jsem postupně ověřila síťové spojení, přístup klíčem a správný obsah stránky na portu 8081.

[Ubuntu Server a ověření z Windows](https://github.com/DockyH/linux-server-case-study) · [Kontrola v Bashi](https://github.com/DockyH/linux-server-case-study/blob/main/overeni.sh)

### DogTrip Česko

Jak vybrat okruh s ohledem na to, co pes zvládne? V seznamu rozlišuji délku trasy, vzdálenost na start a známé překážky. Uložený výlet musí dávat smysl i mimo dosah mobilního signálu.

**Webová aplikace v soukromé zkoušce** · 259 okruhů v testovaném katalogu  
[Mapa a výsledek zkoušky](pripady/dogtrip.md) · [Jak rozděluji práci mezi AI agenty](pripady/ai.md)

## Nástroje pro pracovní provoz

### Kalkulačky energií

V práci jsem lidem vysvětlovala, proč se jim mění záloha na energie. Nástroje, které jsem si k tomu navrhla, začali používat i kolegové. V navazující aplikaci odděluji cenu energie, distribuci a stálé platby.

**Veřejné demo s modelovými cenami** · React, TypeScript, Vitest, Playwright  
[Spustit demo](https://www.docky.cz/demo/kalkulacka-energii/) · [Ověření mezních hodnot](https://github.com/DockyH/kalkulacka-zaloh-demo) · [Výkup přetoků a smluvní pokuty](pripady/energie.md)

### Docházka a podklady pro mzdy

Ke společnému plánu směn jsem pro tým navrhla osobní evidenci času. Výkazy v Excelu se několik měsíců používaly při zpracování mezd. Ve veřejném demu si můžete vyzkoušet, jak opravit překryv absence s odpracovanou dobou.

**Interní systém z praxe** · samostatné veřejné demo s fiktivními daty  
[Otevřít studii a demo](https://github.com/DockyH/dochazka-pro-mzdy) · [Ukázka výkazu v Excelu](https://github.com/DockyH/dochazka-pro-mzdy/blob/main/ukazky/Dochazka-A01.xlsx) · [Rozbor chyby](pripady/hlaseni.md)

### Přepravní doklady z telefonu

Řidič odešle snímek a ztratí signál. Jak má kancelář přijmout jen jediný doklad, když odeslání zopakuje? Navrhla jsem oddělené potvrzení přijetí originálu a stav záložní kopie.

**Anonymizovaný prototyp** · spustitelný model opakovaného požadavku v Pythonu a SQLite  
[Postup řidiče a kanceláře](https://github.com/DockyH/prepravni-doklady) · [Kód v Pythonu](https://github.com/DockyH/prepravni-doklady/blob/main/potvrzeni.py)

## Automatizace a infrastruktura

- **[Vydávání webu docky.cz](pripady/web.md)** · GitHub Actions sestaví dvě vybrané revize, zkontroluje je, zazálohuje dosavadní web a nasadí výsledek. [Otevřít web](https://www.docky.cz/)
- **[Převod údajů ze zprávy do výpočtu](https://github.com/DockyH/kalkulacka-zaloh-demo/blob/main/automatizace/README.md)** · Na pěti simulovaných odpovědích AI ukazuji, jak odhalit záměnu měsíce za rok před předáním dat do JSON.
- **[Správce úkolů v Pythonu](pripady/python.md)** · Můj program z kurzu a ukázka, proč může zadání nuly smazat poslední položku.

## Praxe a vzdělání

Pracovala jsem v zákaznické podpoře, na Service Desku L1 a v energetickém backoffice. V systému Jira jsem vyhodnocovala požadavky a předávala incidenty technikům. Z provozu znám také SAP a správu systému Daktela.

**Analýza požadavků a návrh aplikací** · U [Dog Health](pripady/dog-health.md) ukazuji, jak se z jediné otázky o vývoji potíží stane pravidlo pro zadávání a vyhodnocování dat.

**Manuální testování a přejímka** · Pro [Docházku](pripady/hlaseni.md) jsem popsala, jak zopakovat nesoulad ve výkazech. U [DogTripu](pripady/ai.md) převádím situace z terénu na testovací scénáře a akceptační kritéria. V Testing Akademii jsem si vyzkoušela i testování API v Postmanu.

**Samostudium** · Na vlastních projektech si průběžně rozšiřuji znalosti Linuxu, automatizace a práce s AI. V kurzu Pythonu jsem si sama napsala správce úkolů. Po smazání úkolu se seznam přečísluje. Když jsem později řešila příjem dokladů, potřebovala jsem poznat stejné odeslání i při výpadku spojení. Tam už musí mít požadavek stálý identifikátor.

[Správce úkolů a práce s pořadím](pripady/python.md) · [Opakovaný přenos dokladu](https://github.com/DockyH/prepravni-doklady)

**Kurzy ENGETO** · Junior Linux Administrator (2026), AI Masterclass (2026), Junior Tester (2025)

[Hana Dočekalová](README.md) · [h.docekalova@docky.cz](mailto:h.docekalova@docky.cz)

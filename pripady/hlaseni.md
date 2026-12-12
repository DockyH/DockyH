# V přehledu měsíce chybí OČR při souběhu s prací

**Rozbor datového nesouladu a předání vývoji** · rekonstruovaný test na smyšlených datech

V červenci jsem při kontrole červnového výkazu upozornila na chybějící ošetřování člena rodiny (OČR). Při přípravě portfolia se podařilo odděleně zopakovat jeden možný mechanismus v dochované výpočetní logice. Tento text je nově zpracované hlášení. Skutečný záznam z pracoviště ani původní data nepotřebuji zveřejňovat.

## Co předávám k řešení

**Dopad** · souhrn za měsíc může vést ke špatnému převzetí podkladů. Před předáním bych vyžádala kontrolu dotčených dnů a porovnala oba výkazy. Chybnou výplatu nemám doloženou.

**Postup pro původní výpočet**

1. V květnu 2026 vezměte modelový profil s šestihodinovým úvazkem. Na jeden pracovní den zadejte v týmové evidenci celodenní OČR. Ostatní dny ponechte bez dalších absencí.
2. V osobní evidenci za stejný den uveďte dvě hodiny práce.
3. Porovnejte OČR na měsíčním listu, květnový sloupec v ročním přehledu a součet za celý rok.

| Místo kontroly | Pozorováno v izolovaném výpočtu |
|---|---|
| Měsíční list | 6 h OČR |
| Květen na ročním listu | Prázdná buňka |
| Celý rok | 6 h OČR |

**Očekávám**, že stejná absence bude dohledatelná ve všech třech pohledech a sporná délka bude označena k ověření. O správném počtu hodin nelze rozhodnout pouhým odečtením dvou čísel.

**Vodítko pro vývoj** · v jednom výpočtu stačil jakýkoli zápis z osobního portálu, aby potlačil týmovou absenci stejného dne. Jinde rozhodoval i druh zápisu. Výsledek se týká vybraných funkcí původního kódu. Historický sešit, původní server a přesná příčina červnového případu zůstávají neověřené.

## Jak bych převzala změnu

V [samostatném demu](https://github.com/DockyH/dochazka-pro-mzdy) je pro modelový den doložená čtyřhodinová absence. Její potvrzení je nové pravidlo ukázky. Vstupy i výstupy lze zkoušet bez původní aplikace.

- **Před potvrzením** musí být export blokovaný. Součet 116 hodin převyšuje plán 114 hodin.
- **Po potvrzení** musí zůstat dvě hodiny práce v daném dni. Měsíční výkaz a přehled se shodnou na 110 hodinách práce a 4 hodinách OČR.
- **Kontrolní případ** s lékařem v obou evidencích nesmí tutéž návštěvu započíst dvakrát.

Úspěch této ukázky nedokládá nasazení opravy v interním systému.

[Katalog projektů](../katalog.md) · [Hana Dočekalová](../README.md)

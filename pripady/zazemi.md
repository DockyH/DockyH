# AmiHaTech | Co potřebuji k obnově aplikace

**Správa vlastních projektů · zálohování · práce s vývojovými agenty**

U osobního webu potřebuji po chybě rychle vrátit předchozí soubory. U Dog Health má majitel po výměně telefonu najít zprávu u správného psa a otevřít její originál. Podle toho, co má člověk po obnově dokázat, určuji, které části aplikace je potřeba uchovat a jak výsledek převezmu.

## Web a blog mají rozdílná data

Před [vydáním webu](web.md) ukládá GitHub Actions předchozí soubory. Kdyby se rozbilo rozložení stránky, mohu se vrátit k dřívější podobě webu. Komentáře a statistiky blogu ale obsluhuje PHP a databáze MariaDB. Vrátit spolu se stránkou také starší databázi by mohlo znamenat ztrátu novějších komentářů.

Proto bych při chybě nejdřív oddělila problém se zobrazením od problému s daty. Hosting nabízí samostatné body obnovy souborů a databáze. Jejich společné obnovení chci vyzkoušet na oddělené kopii s kontrolními daty.

## Dog Health potřebuje i původní dokument

V interní verzi [Dog Health](dog-health.md) spolupracuje mobilní aplikace s API. PostgreSQL uchovává záznamy a vazby na dokumenty, samotné soubory mají vlastní úložiště. Pro zkoušky obnovy existuje oddělené prostředí.

| Co mohu doložit | Jak tomu rozumím |
|---|---|
| 17 záznamů v úložišti pro obnovu za 16 dnů v řadě, od 27. listopadu do 12. prosince 2026 | V evidenci je položka pro každý den sledovaného období. |
| Úspěšná zkouška obnovy podle protokolu z 27. listopadu | Výsledek se vztahuje k této zkoušce. Pro novější kopii potřebuji samostatné ověření. |

**Moje podmínka pro převzetí.** Na druhém zařízení bez místních dat se musí otevřít původní soubor u správného psa. Porovnám jeho kontrolní otisk s originálem. Pokud se zobrazí jen náhled z mezipaměti, požadavek zůstává otevřený. Tento krok u posuzované mobilní verze ještě čeká na potvrzení.

## Co předávám Codexu

Při vývoji odděluji přípravu změny, její kontrolu a rozhodnutí o vydání. V zadání určuji, co musí po změně fungovat a kdy se má práce zastavit. S Codexem řeším implementaci a automatizaci kontrol. Výsledky vztahuji ke konkrétní verzi aplikace a API.

Při přípravě jedné verze pro Android se změnil registrační formulář až po sestavení instalačního balíčku. Zkouška původního balíčku proto nemohla potvrdit chování nového formuláře. Pro příští předání chci uvádět na jednom místě obě použité verze, výsledek kontroly a přesný krok, který ještě chybí. Další člověk nebo agent pak může pokračovat od správné verze.

[Katalog projektů](../katalog.md) · [Hana Dočekalová](../README.md)

# Dog Health · Jak se mění zdravotní stav psa v čase

**Vlajková aplikace AmiHaTech** · Návrh produktu, analýza dat, vedení vývoje s AI a přejímka

Když mi veterinář doporučil sledovat u mého psa několik hodnot, začala jsem přemýšlet, co budu potřebovat při další kontrole. Kdy se potíže objevily poprvé? Jak často se vracely? Co se v té době změnilo v léčbě a co ukázala vyšetření?

Z téhle zkušenosti vychází Dog Health. Vyvíjím mobilní aplikaci pro dlouhodobou péči o psy, zvlášť pro domácnosti, které řeší chronické onemocnění. Při návrhu vycházím z toho, že majitel zná běžný den svého psa, veterinář má výsledky vyšetření a o každodenní péči se často dělí několik lidí.

[Ukázky rozhraní a sdílení péče](https://github.com/DockyH/amihatech/blob/main/produkty/dog-health.md) · [Moje další projekty](../katalog.md)

## Ubylo potíží, nebo jen záznamů?

Při návrhu grafů potřebuji vědět, co přesně číslo znamená. V následujícím modelovém příkladu porovnávám dva stejně dlouhé úseky před změnou léčby a po ní. Počítám dny, kdy majitel pozoroval stejný příznak. Pokud ho během jednoho dne zaznamená třikrát, pořád je to jeden den.

![Modelový příklad. Za prvních 14 dní bylo 6 dnů s potížemi a 8 bez potíží. Za druhých 14 dní byly 3 dny s potížemi, 6 bez nich a 5 dní bez záznamu.](../obrazky/portfolio/srovnani-obdobi.png)

Na první pohled klesl počet dní s potížemi ze šesti na tři. Ve druhém období ale chybí pět dní pozorování. Skutečný počet proto může být **od tří do osmi**. Z těchto údajů samotných nelze říct, jestli se potíže objevovaly méně často.

**Co to mění v návrhu?** Už při zadávání potřebuji odlišit den bez potíží od dne bez pozorování. V grafu chci ukázat i mezery. Při změně období se musí přepočítat počet sledovaných dní i počet dní bez údajů.

*Modelová ukázka pro portfolio používá smyšlená data. Ilustruje pravidlo pro práci s neúplnými údaji.*

## Jak propojuji události

U každého psa vedu zvlášť pozorování z domova, měření, návštěvy ordinace, nálezy a průběh léčby. V jednom pohledu na časovou osu má být vidět, co se stalo před konkrétní kontrolou i po ní. U veterinárního nálezu zachovávám odkaz na původní zprávu.

<img src="../obrazky/portfolio/dog-health.png" width="320" alt="Milova zdravotní karta. Domácí pozorování ze 14. října a o dva dny později návštěva s připojenou zprávou.">

*Zdravotní karta s modelovými údaji. U každé události je vidět zdroj.*

## Jedna zpráva, tři různá data

Vyšetření proběhlo 12. ledna, zprávu majitel vyfotil 15. ledna a na další kontrolu má přijít 26. ledna. Kdyby aplikace převzala první datum, které v souboru najde, mohla by změnit průběh historie nebo poslat připomínku ve špatný den.

Proto při importu fotografie nebo PDF odděluji rozpoznání textu od potvrzení údajů. Majitel porovná návrh s originálem a zkontroluje psa, typ zprávy a datum. Nález patří do historie k 12. lednu. Budoucí kontrola má své místo v kalendáři telefonu s připomínkou. Pokud se text nepodaří přečíst, chci zachovat možnost ručního zařazení.

## Kdo potřebuje jaké informace

| Situace | Co má majitel k dispozici nebo může předat |
| --- | --- |
| Péče v domácnosti | Společný plán, připomínky a přehled, co už kdo udělal a co zbývá. |
| Odborná kontrola | Vývoj potíží ve vybraném období, změny léčby, grafy a původní výsledky vyšetření. |
| Víkendové hlídání | Denní režim, důležitá omezení, alergie a kontakty pro případ nouze. |

Rozsah sdílení navrhuji podle účelu. O tom, co komu předá, rozhoduje majitel. U domácnosti s více psy musí být i po přepnutí profilu zřejmé, čí údaje člověk právě sdílí.

## Jak kontroluji výsledek práce s AI

V jednom reportu jsem četla, že zkušební importy prošly. Na vlastním telefonu jsem přitom nedokázala načíst ani fotku, ani PDF. Při dalším ověřování se podařilo problém zopakovat po obnovení účtu, když ještě nebyl vybraný pes.

Z toho vychází moje podmínka pro převzetí. Kontrola začíná výběrem souboru v telefonu. Končí až ve chvíli, kdy se u správného psa otevře stejný originál i na jiném zařízení.

<details>
<summary>Jak bych zkontrolovala dva profily a dva telefony</summary>

Pracuji s fiktivní zprávou pro Mila, otevřenou kartou Nory a předem známým kontrolním otiskem souboru.

| Krok | Co ověřuji |
| --- | --- |
| Z karty Nory vyberu Milovu zprávu. | Před uložením vidím profil, mohu ho změnit nebo import ukončit. |
| Opravím navržené datum. | U vyšetření zůstane 12. leden. Termín kontroly se s ním nesloučí. |
| Uložím zprávu a přepnu zpět na Noru. | Dokument je jen u Mila a v historii se objeví jednou. |
| Po synchronizaci otevřu Mila na druhém zařízení bez místních dat. | Otevřu všechny stránky PDF a porovnám kontrolní otisk s originálem. |

</details>

## Co musí zajistit mobilní aplikace a server

Mobilní část stavím na React Native, Expo a TypeScriptu. Při práci bez signálu potřebuji zachovat lokální záznamy i originály. Při opětovném připojení řeším, jak rozpoznat změny ze dvou zařízení a jak uživateli ukázat rozdíl mezi nimi.

Serverová část používá verzované API v Next.js, Prismu a PostgreSQL. Přístup k údajům o psovi závisí na členství v domácnosti. Při obnově kontroluji vazby mezi účtem, profilem psa, událostí a souborem, který má vlastní úložiště.

[Jak navrhuji zálohování a obnovu](zazemi.md) · [Jak vedu vývoj s AI](ai.md) · [Hana Dočekalová](../README.md)

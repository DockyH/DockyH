# Dog Health | Ke kterému psovi patří zpráva?

**Vlastní produkt AmiHaTech · interní verze pro Android**

Pod značkou AmiHaTech vyvíjím mobilní zdravotní kartu psa. Propojuji záznamy majitele s návštěvami ordinace a původní dokumentací. Při návrhu rozhoduji, které údaje se dají převzít ze zprávy, co musí potvrdit člověk a co má zůstat dostupné při výměně telefonu.

V domácnosti se dvěma psy se dá při ukládání zprávy snadno přehlédnout, který profil je právě otevřený. A v dokumentu může být datum návštěvy i datum další kontroly. Proto v návrhu importu musí majitel před zařazením vidět psa, druh dokumentu i datum a mít možnost údaje opravit.

V interní verzi jsem na telefonu ověřila historii péče a graf hmotnosti. [Skutečné rozhraní s modelovými daty](https://www.docky.cz/projekty/dog-health) ukazuje podobu zdravotní karty. Následující scénář je moje podmínka pro přijetí změny v práci s dokumenty.

## Jak spolu mají části řešení pracovat

- **Mobilní aplikace** ukáže původní zprávu vedle převzatých polí. Dokud je majitel nepotvrdí, údaje patří do návrhu.
- **API a databáze** musí při potvrzení zachovat vazbu mezi zvoleným profilem, událostí a dokumentem. Přepnutí obrazovky nesmí změnit příjemce rozpracovaného záznamu bez vědomí uživatele.
- **Úložiště souborů** musí umožnit znovu získat originál. I při správném datu a názvu by samotný zápis v databázi nestačil.

## Jak bych ověřila dvě zařízení a dva profily

**Příprava** · profily Milo a Nora, fiktivní dokument pro Mila. Datum zprávy 12. ledna, příští kontrola 26. ledna. Před zahájením si uložím kontrolní otisk původního souboru.

| Krok | Co budu kontrolovat |
|---|---|
| Otevřu Noru a přidám zprávu pro Mila. | Ještě před uložením vidím zvolený profil a mohu chybu opravit nebo import opustit. |
| Vyberu Mila a opravím navržené datum. | 12. ledna patří ke zprávě. Budoucí kontrola nesmí datum zprávy přepsat. |
| Potvrdím a přepnu zpět na Noru. | V její historii se dokument neobjeví. U Mila je právě jeden záznam. |
| Po synchronizaci otevřu Mila na druhém čistém zařízení. | Otevře se původní soubor. Porovnám jeho otisk, ne jen název nebo náhled. |

Pokud na druhém zařízení vidím pouze náhled, výsledek bych nepřevzala. K hlášení přidám verzi klienta a API, postup, očekávaný výsledek a stav synchronizace. Dokument s osobními údaji do hlášení nepatří.

## Moje odpovědnost

Určuji pořadí funkcí, chování při chybě a přejímací podmínky. Při implementaci a přípravě automatizovaných testů pracuji s Codexem a dalšími nástroji AI. Projekt používá React Native a Expo pro mobil, Next.js pro API a PostgreSQL pro data. Při testování rozlišuji, co uloží telefon, co vrátí server a jestli lze získat původní přílohu.

[Jak navrhuji obnovu](zazemi.md) · [Pohled majitele psa](https://github.com/DockyH/amihatech/blob/main/produkty/dog-health.md) · [Katalog projektů](../katalog.md) · [Hana Dočekalová](../README.md)

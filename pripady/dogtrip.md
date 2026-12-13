# DogTrip Česko

**Plánování výletů podle potřeb psa · webová aplikace v soukromé zkoušce**

Na okruhu u Hádeckých lomů ukazuje mapa přibližně 106 metrů schodů. Podle délky 2,3 km by přitom mohl vypadat jako snadná procházka. Proto jsem chtěla, aby se člověk o překážce dozvěděl už při výběru.

![Detail okruhu u Hádeckých lomů. Na mapě je průběh trasy a vedle ní údaj o schodech a otočných závorách.](../obrazky/portfolio/hady.jpg)

*Detail z verze Na cestě. Mapová data © [přispěvatelé OpenStreetMap](https://www.openstreetmap.org/copyright), ODbL 1.0. Údaje z mapy neznamenají ověření průchodnosti v terénu.*

## Co jsem změnila v zadání

U jedné z předchozích verzí jsem dostala výsledek 79 úspěšných automatických testů. Při vlastním průchodu jsem ale otevřela mapu a viděla zelenou čáru na mřížce. Nedokázala jsem podle ní poznat, kde odbočit.

Mezi podmínky pro převzetí jsem proto zařadila uloženou trasu v kontextu cest, s výchozím bodem a překážkami. Seznam, detail i plánovač musí pro stejnou trasu a tempo uvádět stejnou dobu chůze.

## Jak dopadlo otevření bez sítě

**Na cestě · 13. prosince 2026 · Chromium, šířka 390 px**  
V lokální kopii aplikace s vypnutou sítí proběhla tato zkouška.

1. Po výběru Brna byl v seznamu okruh u Hádeckých lomů se schody. Detail ukázal 2,3 km a 46 minut chůze při 3 km/h.
2. Po uložení výletu se karta prohlížeče zavřela. Ve stejném profilu se soubor otevřel znovu, stále bez sítě.
3. V uložených trasách zůstal okruh. Plánovač zobrazil stejnou délku a čas a vykreslil mapový podklad i stopu.

<img src="../obrazky/portfolio/hady-offline.png" width="345" alt="Mapa znovu otevřeného okruhu v plánovači bez připojení. Viditelná je modrá trasa kolem lomu a jezera.">

*Mapová data © [přispěvatelé OpenStreetMap](https://www.openstreetmap.org/copyright). Výsledek platí pro tento okruh v samostatném HTML souboru. Zkouška na telefonu v terénu a ověření veřejného hostingu zůstávají samostatnými kroky.*

<details>
<summary>Dřívější zkouška verze 4.1 RC2 z 12. prosince 2026</summary>

- **Návrat k výběru.** V Chromiu zůstal filtr nastavený a klávesa Escape vrátila ovládání na název výletu.
- **Dostupnost bez sítě.** Po zavření prohlížeče, vypnutí místního serveru a novém otevření bez sítě byly přístupné uložený okruh i vlastní trasa. Zůstala poznámka, zastávky a karta psa.
- **Zvětšené písmo.** V mobilním profilu WebKitu o šířce 390 px, také s dvojnásobným písmem, byl odkaz na uložené výlety dosažitelný a další uložení nevytvořilo kopii.

Podkladem je záznam zkoušek z 12. prosince 2026. Potvrzuje chování testované verze v uvedených prohlížečích. Zkouška na fyzickém iPhonu, skutečný terén a veřejný hosting jsou samostatné otázky.

</details>

Navrhuji chování aplikace a rozhoduji o převzetí změn. Na implementaci, práci s daty a automatizaci kontrol se podílejí AI agenti.

[Jak vedu vývoj s AI](ai.md) · [Další projekty](../katalog.md) · [Hana Dočekalová](../README.md)

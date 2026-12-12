# DogTrip Česko | Co zůstane po návratu z detailu?

**Nová aplikace ve vývoji · soukromá zkušební verze 4.1 RC2**

Navrhuji plánovač, který při výběru výletu bere v úvahu potřeby psa. Kratší ze dvou tras může mít schody. Chci, aby o známé překážce člověk věděl, ještě než okruh uloží. V návrhu proto odděluji vzdálenost ke startu, délku trasy a známé překážky.

Při zkoušení jsem klikala na název výletu a čekala, že se otevře detail. Po uložení jsem zase nevěděla, kde výlet najít. Z těchto dvou zkušeností jsem odvodila, co musí fungovat i po změně obrazovky. Starší letní plánovač v Macaly je jiná aplikace.

## Jak má fungovat návrat a uložení

1. Vyberu obec a filtry. Název výletu otevře podrobnosti. Když se vrátím, nechci hledat stejnou trasu od začátku.
2. Po uložení chci vidět, kde výlet znovu najdu. Opakované uložení stejného okruhu nesmí vytvořit druhou položku.
3. Před cestou potřebuji vědět, zda výlet půjde otevřít i bez signálu. Samotné potvrzení o uložení takovou jistotu nedává.

## Co dokládá zkouška verze RC2

- **Návrat k výběru.** V Chromiu zůstal filtr nastavený a klávesa Escape vrátila ovládání na název výletu.
- **Dostupnost bez sítě.** Po zavření prohlížeče, vypnutí místního serveru a novém otevření bez sítě byly přístupné uložený okruh i vlastní trasa. Zůstala poznámka, zastávky a karta psa.
- **Zvětšené písmo.** V mobilním profilu WebKitu o šířce 390 px, také s dvojnásobným písmem, byl odkaz na uložené výlety dosažitelný a další uložení nevytvořilo kopii.

Podkladem je záznam zkoušek z 12. prosince 2026. Potvrzuje chování testované verze v uvedených prohlížečích. Zkouška na fyzickém iPhonu, skutečný terén a veřejný hosting jsou samostatné otázky.

Vedu návrh a rozhoduji o převzetí změn. Na implementaci, zpracování dat a automatizaci testů se podílela AI. U odkazu na externí místo bych zvlášť ověřila, zda se otevřel opravdu hledaný cíl a jestli se po návratu zachoval výběr.

[Práce s AI na příkladu DogTripu](ai.md) · [Jak vybírat výlet podle potřeb psa](https://github.com/DockyH/amihatech/blob/main/produkty/dogtrip.md) · [Katalog projektů](../katalog.md) · [Hana Dočekalová](../README.md)

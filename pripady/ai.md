# Jak vedu vývoj s AI

Když dostanu výsledek od AI, pročtu si, co se změnilo, které situace prošly testy a co zůstalo mimo ně. V GitHubu porovnám změny se zadáním. U důležitých kroků si otevřu aplikaci a zkusím se dostat ke stejnému výsledku jako člověk, který ji bude používat.

## Když se výsledek liší od reportu

**[Dog Health](dog-health.md)** · Podle reportu se testovací zprávy podařilo importovat. Já se na telefonu nedostala ani k načtení fotografie nebo PDF. Proto při přejímce začínám už výběrem souboru v telefonu. Na konci potřebuji po přihlášení na jiném zařízení otevřít původní zprávu u správného psa.

**[DogTrip Česko](dogtrip.md)** · U jedné verze hlásila AI 79 úspěšných testů. Po otevření mapy jsem na ní viděla jen zelenou čáru na mřížce. Při jiném průchodu jsem po uložení výletu nevěděla, kde ho zase najdu. Zadání jsem proto doplnila o konkrétní situaci před odchodem z domu a po ztrátě signálu.

## Co rozhoduji já

Vybírám problém, porovnávám návrhy a určuji chování aplikace. Práci rozděluji mezi AI agenty, s Codexem řeším implementaci a výsledky nechávám nezávisle zkontrolovat. Když něco nesedí, popíšu, kde jsem se zastavila, co jsem očekávala a co se skutečně stalo. Podle toho změnu převezmu, nebo ji vrátím k opravě.

## Jak vypadá moje zadání pro vývoj

*Následující příklad je nově zpracovaný podle problému z projektu.*

> Po uložení okruhu musí být zřejmé, jak otevřít uložené výlety. Zachovej vybranou obec, filtry i návrat klávesnicí. Odděl informaci o uložení od připravenosti bez sítě. U stejného okruhu nesmí opakované uložení vytvořit další položku. Uveď, kterou verzi jsi prověřil, co se po restartu skutečně otevřelo a co ještě vyžaduje zkoušku na telefonu.

| Krok | Co potřebuji k rozhodnutí |
|---|---|
| Návrh | Rozlišit otevření detailu, návrat k výběru a přístup k uložené trase. |
| Implementace s AI | Odkaz na změnu a popis dopadu na navigaci, stav filtrů a místní data. |
| Samostatná kontrola | Průchod klávesnicí, opakované uložení, zvětšené písmo a nové otevření bez sítě. |
| Převzetí | Porovnat výsledek s očekáváním pro tentýž prohlížeč a sestavení. Chybějící ověření zaznamenat zvlášť. |

V [soukromé verzi 4.1 RC2](dogtrip.md) prošlo v Chromiu otevření po restartu bez sítě. Ve WebKitu se dal při dvojnásobném písmu otevřít seznam uložených výletů. Zkouška v terénu na fyzickém iPhonu je další samostatný krok.

## Když je AI součástí navrženého procesu

U [energetického příkladu](https://github.com/DockyH/kalkulacka-zaloh-demo/blob/main/automatizace/README.md) má model navrhnout údaj ze zprávy. Běžný program zkontroluje hodnotu, jednotku, období a rozsah. Člověk porovná návrh s podkladem. V ukázce lze změnit vstup, odmítnout návrh nebo potvrdit opravu. Modelové odpovědi jsou předem připravené. Pravidla se vyhodnocují v prohlížeči.

U vlastního webu už používám také naplánovanou měsíční kontrolu v ChatGPT. Sleduje dostupnost a odkazy, srovnává stav s předchozí kontrolou a má upozornit na podstatné změny. O případném zásahu rozhoduji samostatně. [Jak probíhá vydání webu](web.md)

[Katalog projektů](../katalog.md) · [Hana Dočekalová](../README.md)

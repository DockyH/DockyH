# Jak vedu vývoj s AI

**Příklad z DogTripu · návrh řešení, rozdělení práce a rozhodnutí o převzetí**

Při plánování výletu jsem po uložení nevěděla, kde ho zase najdu. Tlačítko oznámilo úspěch, ale já jsem před cestou potřebovala umět výlet otevřít i bez signálu. Rozdělila jsem proto situaci na dvě otázky. Kam se uživatel dostane po uložení? A co dokáže otevřít po zavření prohlížeče bez připojení?

## Co rozhoduji já

Vybírám problém, porovnávám možné postupy a určuji chování aplikace. U delších úloh rozděluji práci mezi agenty. S Codexem řeším implementaci a automatizované kontroly, další pohled využívám pro nezávislou revizi. V GitHubu procházím změny a výsledky. U sporného výsledku se vracím k tomu, co se stane uživateli.

V [původním článku na docky.cz](https://www.docky.cz/blog/openai-dots-kdyz-ai-prestane-cekat-na-zadani) popisuji, jak jsem se k tomuto způsobu práce dostala.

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

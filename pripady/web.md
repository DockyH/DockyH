# docky.cz | Jak vydávám web a kalkulačku společně

**Osobní web v provozu · GitHub Actions · Český hosting**

Když na [docky.cz](https://www.docky.cz/) vydávám nový článek, součástí webu je i [kalkulačka energií](https://www.docky.cz/demo/kalkulacka-energii/). Vyvíjím ji v samostatném projektu. Na web patří jen omezená verze s vybranými daty. Potřebuji proto vědět, kterou kalkulačku dostanou návštěvníci i ve chvíli, kdy měním jen text blogu.

**Od 17. září do 3. prosince 2026 uspělo všech 18 dohledaných produkčních běhů.** Jde o výsledky vydání v GitHub Actions. Pro průběžnou péči o web mám v ChatGPT nastavenou také měsíční kontrolu.

## Co nechávám na automatizaci

Rozhoduji o obsahu, rozsahu veřejné ukázky a vydání. S Codexem připravuji změny i opakovatelné kontroly. Vydání se spouští ručně na GitHubu. Od té chvíle postupuje automaticky a soubory nemusím přenášet přes administraci hostingu.

1. **Výběr verzí.** GitHub Actions porovná zdroj webu s revizí, pro kterou byl běh spuštěn. Z druhého projektu načte předem určenou revizi dema.
2. **Samostatné sestavení.** Po kontrole závislostí ověří Playwright chování dema v Chromiu. Při vydání 3. prosince se vyžadovalo všech 15 úspěšných scénářů. Vynechaný scénář nebo test, který prošel až při opakování, by vydání zastavil.
3. **Spojení projektů.** Do webu se vloží sestavené demo. Ještě před připojením k hostingu proběhne kontrola obsahu výsledného balíčku.
4. **Záloha a nasazení.** Před zápisem se uloží archiv dosavadních souborů. Pak následuje přenos, kontrola souborů a ověření odezvy blogového API. Při chybě zápisu se skript pokusí obnovit původní soubory.

## Co by měl vidět návštěvník

Ve veřejné kalkulačce zvolte **Plyn → Měsíční průměr → kWh**. Hodnota 1 250 kWh měsíčně odpovídá ročnímu limitu ukázky. Při zvýšení o jedinou kilowatthodinu se má odhad skrýt a po návratu znovu zobrazit. Tak lze přímo na webu ověřit hranici zveřejněných dat.

## Co chci doplnit

Mezi schválením změny a spuštěním vydání může na hlavní větvi přibýt další úprava. Chci proto při spuštění porovnávat i identifikátor schválené revize. U článku bych po nasazení navíc otevřela přímo jeho adresu a porovnala nadpis s položkou v RSS. Tím by se zachytil i případ, kdy úvodní stránka funguje, ale konkrétní článek čtenář nenajde.

[Co pokrývá záloha webu](zazemi.md) · [Katalog projektů](../katalog.md) · [Hana Dočekalová](../README.md)

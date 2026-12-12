# Dvě kalkulačky z energetiky

**Historické projekty · HTML, CSS a JavaScript · veřejný zdrojový kód**

U výkupu elektřiny může i kladná cena za megawatthodinu vést k zápornému výsledku. U předčasného ukončení smlouvy zase záleží na tom, jak se odhadne zbývající spotřeba. Pro každou z těchto situací jsem připravila samostatný formulář. Oba ukazují i mezivýsledky, aby se dalo vysvětlit, která položka změnila konečnou částku.

## Kdy se paušál vyrovná hodnotě přetoků?

Kalkulačka přepočítá každou změnu vstupu přímo v prohlížeči. Hodnotu elektřiny dodané do sítě a součet měsíčních poplatků zobrazí zvlášť. Pokud některý údaj smažu, celková částka zmizí. Chybějící údaj by se jinak mohl snadno zaměnit za nulu.

**Modelový příklad.** Za celé období dodám do sítě 0,6 MWh při ceně 1 000 Kč za MWh. Hodnota přetoků je 600 Kč. Co se stane, když při stejném množství elektřiny změním počet měsíců s paušálem 50 Kč?

| Období | Součet paušálů | Výsledek |
|---|---:|---:|
| 11 měsíců | 550 Kč | +50 Kč |
| 12 měsíců | 600 Kč | 0 Kč |
| 13 měsíců | 650 Kč | −50 Kč |

[Jak JavaScript rozlišuje tři výsledky a neúplné zadání](https://github.com/DockyH/kalkulacka_vypocet_pretoku_fotovoltaika/blob/main/kalkulacka_pretoky_vykup.html#L212-L267)

## Co ovlivní výpočet smluvní pokuty?

Z termínu ukončení smlouvy a konce fixace odvodím počet zbývajících dnů. Formulář ukáže odhad spotřeby do konce fixace a umožní porovnat dvě smluvní varianty. Spotřebitel a firma mají samostatnou jednorázovou částku a společnou sazbu za neodebranou MWh.

Když změním pouze jednorázovou částku pro firmu, výsledek pro domácnost i odhad spotřeby musí zůstat stejné. Tak si lze ověřit, které vstupy výpočty sdílejí.

[Jak se z dat a spotřeby odvodí jednotlivé částky](https://github.com/DockyH/kalkulacka_smluvni_pokuty/blob/main/kalkulacka_sankci.html#L429-L501)

Historická verze počítá s třicetidenním měsícem a pevně zadanými koeficienty. Obě ukázky slouží k vysvětlení výpočetních pravidel. Pro posouzení konkrétní smlouvy by bylo třeba ověřit její podmínky, platné sazby a předpisy.

[Katalog projektů](../katalog.md) · [Hana Dočekalová](../README.md)

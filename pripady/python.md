# Python | Proč by nula mohla smazat poslední úkol?

**Správce úkolů · moje programování při studiu Pythonu · březen 2025**

V kurzu Pythonu jsem programy psala sama. Jedním z dochovaných příkladů je správce úkolů pro příkazovou řádku. Uživatel přidá úkol s názvem a popisem, zobrazí seznam a podle čísla vybere položku k odstranění.

[Otevřít původní kód z 19. března 2025](https://github.com/DockyH/certifikat_task_manager/blob/996be3e3aec29a7ec8317b8e496cb574c8f8f44b/Task_manager.py)

## Co se děje při zadání čísla

Úkoly jsem uložila do seznamu slovníků. Lidé při výběru počítají od jedné, Python čísluje pozice v seznamu od nuly. Při výpisu proto používám `enumerate(ukoly, start=1)`. Při mazání převádím číslo z nabídky zpátky na index.

V tom je malá past. Kdybych od zadané nuly rovnou odečetla jedničku, dostala bych `-1`. Python by vybral poslední úkol. Proto ještě před odebráním ověřuji, zda číslo odpovídá některé ze zobrazených položek.

```python
if 1 <= cislo <= len(ukoly):
    smazany_ukol = ukoly.pop(cislo - 1)
```

[Celá obsluha mazání ve zdrojovém souboru](https://github.com/DockyH/certifikat_task_manager/blob/996be3e3aec29a7ec8317b8e496cb574c8f8f44b/Task_manager.py#L31-L49)

## Jak si to vyzkoušet

Stáhněte soubor `Task_manager.py` a ve složce se souborem spusťte `python3 Task_manager.py`. Ve Windows lze použít `py Task_manager.py`. Stačí Python 3.6 nebo novější.

1. Volbou **1** přidejte dva úkoly. Oba pojmenujte „Odečet“, do prvního popisu napište „Elektřina“ a do druhého „Plyn“.
2. Vyberte **3** a jako číslo úkolu zadejte **0**. Při výpisu volbou **2** musí zůstat oba úkoly.
3. Znovu vyberte **3**, tentokrát odstraňte úkol číslo **1**. Další výpis ukáže jedinou položku „Odečet – Plyn“, nově pod číslem 1.

Při opakování tohoto scénáře pro portfolio program nulu odmítl a po odebrání první položky zůstal v seznamu pouze plyn. Dva stejné názvy ukazují, proč při mazání záleží na výběru konkrétního záznamu. Data zůstávají v paměti po dobu běhu programu. Volba **4** práci ukončí.

## Od cvičení k aplikacím

Po smazání úkolu se pořadí změní. V aplikaci, kde se k záznamu vrací více lidí, proto potřebuji stálý identifikátor. U [přepravních dokladů](https://github.com/DockyH/prepravni-doklady) řeším podobnou otázku. Jak při výpadku spojení poznat, že řidič opakuje stejné odeslání?

Původní cvičení zůstává v historické podobě. Model předání dokladu v Pythonu a SQLite vznikl později pro portfolio s využitím AI.

[Katalog projektů](../katalog.md) · [Hana Dočekalová](../README.md)

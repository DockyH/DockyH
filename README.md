<p>
<picture>
  <source media="(max-width: 600px)" srcset="obrazky/portfolio/hana-m-cs.jpg">
  <img src="obrazky/portfolio/hana-cs.jpg" width="100%" alt="Hana Dočekalová. Analýza potřeb a návrh aplikací. Linux, automatizace a vývoj s AI. Ukázky Dog Health a DogTrip Česko.">
</picture>
</p>

**Když mi pracovní nástroj nevyhovuje, nečekám, až ho někdo vylepší. Navrhnu vlastní.**

V AmiHaTech vedu vývoj webových a mobilních aplikací od technické analýzy po nasazení. Navrhuji rozhraní, API i datový model. Vyvíjím s pomocí AI, kontroluji kód a aplikace sama testuji. Pracuji s Linuxem a Bashem. V GitHub Actions automatizuji testy a zálohy webu.

K čemu zákazník potřebuje export dat? Jestli z nich každý pátek ručně sestavuje stejný přehled, navrhnu, aby ho aplikace připravila sama.

[Portfolio v PDF](Hana_Docekalova_portfolio.pdf) · [Všechny projekty](katalog.md) · [docky.cz](https://www.docky.cz/) · [English](README.en.md) · [Napište mi](mailto:h.docekalova@docky.cz)

## Dog Health · Vlajková aplikace AmiHaTech

Vyvíjím mobilní aplikaci pro dlouhodobou péči o psy, zejména při chronických onemocněních. **Vrátily se potíže už před změnou léčby, nebo až po ní?** Aby mohl majitel veterináři ukázat, jak se stav psa vyvíjel, propojuji domácí pozorování a měření s výsledky vyšetření a průběhem léčby. Analýza dat a grafy pomáhají porovnat různá období. V grafu rozlišuji den bez potíží od dne, kdy si majitel nic nezapsal.

Z fotografie nebo PDF veterinární zprávy aplikace navrhne údaje ke kontrole. Na ně navazuje plán péče, který může sdílet celá domácnost. Termíny a připomínky propojuji s kalendářem telefonu.

**Kdo psa hlídá o víkendu, potřebuje jiné informace než veterinář.** Proto navrhuji sdílení tak, aby majitel mohl vybrat, komu předá zdravotní historii a komu denní režim, alergie a nouzové kontakty.

[Prohlédnout Dog Health](https://github.com/DockyH/amihatech/blob/main/produkty/dog-health.md) · [Analýza požadavků a kontrola výsledků](pripady/dog-health.md)  
React Native · Expo · TypeScript · Next.js · PostgreSQL

## Linux · Správa a ověření webového serveru

V Linux Akademii jsem ve VirtualBoxu zprovoznila **Ubuntu Server**. Nastavila jsem Apache s PHP a přihlašování přes SSH pomocí klíče. Z Windows jsem ověřila, že se na portu 8081 otevře správná stránka.

[Postup a výsledek](https://github.com/DockyH/linux-server-case-study) · [Kontrola v Bashi](https://github.com/DockyH/linux-server-case-study/blob/main/overeni.sh)

## Co se osvědčilo v provozu

- **[Kalkulačky energií](https://www.docky.cz/demo/kalkulacka-energii/)** jsem navrhla, abych zákazníkům mohla ukázat, jak se do měsíční zálohy promítá spotřeba, distribuce a stálé platby. Začali je používat i kolegové.
- **[Docházka](https://github.com/DockyH/dochazka-pro-mzdy)** začala jako týmový plán směn. Doplnila jsem osobní evidenci času a výkazy v Excelu, podle kterých se několik měsíců připravovaly mzdy.

## DogTrip Česko · Jak vedu vývoj s AI

Plánovač výletů se psem ve zkušební verzi nabízí 259 okruhů. Ten u Hádeckých lomů měří jen 2,3 km, ale mapa ukazuje přes sto metrů schodů. Proto na známé překážky upozorňuji už při výběru trasy.

Práci rozděluji mezi AI agenty a s Codexem řeším implementaci. V reportu k jedné verzi DogTripu stálo **79 úspěšných testů**. Pak jsem otevřela mapu. Zelená čára na mřížce by mě z lesa nedostala. Vrátila jsem výsledek k přepracování a upřesnila, co musí člověk na mapě poznat i bez signálu.

[Jak zadávám práci](pripady/ai.md) · [Jak dopadla zkouška bez signálu](pripady/dogtrip.md)

## Jak se učím dál

Při samostudiu se často vracím k tomu, co už umím udělat ručně, a zkouším, jak to automatizovat.

Výchozí stránku Apache bych v prohlížeči poznala na první pohled. **Jak ji pozná skript, když obě stránky hlásí HTTP 200?** V [ukázce v Bashi](https://github.com/DockyH/linux-server-case-study) proto kromě portu a stavu odpovědi kontroluji i titulek stránky.

## Automatizace a technické ukázky

**[Přepravní doklady](https://github.com/DockyH/prepravni-doklady)** · Řidiči po odeslání fotky vypadne signál. Jak mu při dalším pokusu potvrdit přijetí, aby v kanceláři nevznikl druhý záznam? [Ukázka v Pythonu a SQLite](https://github.com/DockyH/prepravni-doklady/blob/main/potvrzeni.py)

**[Automatizace nasazení s GitHub Actions](pripady/web.md)** · Automatizuji sestavení, kontroly, zálohu a vydání webu s kalkulačkou. Od 17. září do 3. prosince 2026 uspělo všech 18 doložených produkčních běhů.

[Od cvičení v Pythonu k návrhu aplikací](pripady/python.md) · [Praxe a vzdělání](katalog.md)

---

**Ráda se potkám s týmem, kde propojím IT analýzu, návrh aplikací a automatizaci procesů.**  
Hana Dočekalová · [h.docekalova@docky.cz](mailto:h.docekalova@docky.cz) · [Portfolio v PDF](Hana_Docekalova_portfolio.pdf)

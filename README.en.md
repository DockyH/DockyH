<p>
<picture>
  <source media="(max-width: 600px)" srcset="obrazky/portfolio/hana-m-en.jpg">
  <img src="obrazky/portfolio/hana-en.jpg" width="100%" alt="Hana Dočekalová. Customer needs and app design. Linux, automation and AI-assisted development. Screens from Dog Health and DogTrip Česko.">
</picture>
</p>

**When a tool I use at work falls short, I don’t wait for someone else to improve it. I design my own.**

At AmiHaTech, I lead web and mobile app development from technical analysis through deployment. I design user interfaces, APIs and data models. I develop with AI assistance, review the code and test the apps myself. I work with Linux and Bash, and use GitHub Actions to automate website tests and backups.

Why does a client need a data export? If they compile the same report by hand every Friday, I suggest having the app generate it for them.

[Portfolio PDF (Czech)](Hana_Docekalova_portfolio.pdf) · [Project index (Czech)](katalog.md) · [docky.cz](https://www.docky.cz/en/) · [Česky](README.md) · [Get in touch](mailto:h.docekalova@docky.cz)

## Dog Health · AmiHaTech’s flagship app

I’m building a mobile app for long-term care, especially for dogs with chronic conditions. **Did the symptoms return before or after a change in treatment?** I bring home observations and measurements together with veterinary findings and treatment history. Charts and data analysis help owners compare periods and show the vet what changed between visits. My charts distinguish a day with no symptoms from one with no recorded observations.

The app extracts details from photos and PDF reports for the owner to check. I’m connecting the household’s shared care plan to the phone’s calendar and reminders.

**Someone looking after the dog for a weekend needs different information from a vet.** I’m designing sharing controls so owners can choose who sees the medical history and who receives daily instructions, allergy information and emergency contacts.

[Explore Dog Health](https://github.com/DockyH/amihatech/blob/main/produkty/dog-health.md) · [Requirements analysis and hands-on testing](pripady/dog-health.md)  
React Native · Expo · TypeScript · Next.js · PostgreSQL

## Linux · Setting up and verifying a web server

In my Linux course, I set up **Ubuntu Server** in VirtualBox, configured SSH key authentication and installed Apache with PHP. From Windows, I verified that port 8081 served the expected page.

[Setup and results](https://github.com/DockyH/linux-server-case-study) · [Bash example](https://github.com/DockyH/linux-server-case-study/blob/main/overeni.sh)

## Tools people have used at work

- **[Energy calculators](https://www.docky.cz/demo/kalkulacka-energii/)** · I designed these to show customers how usage, distribution costs and fixed charges affect monthly payments. My colleagues started using them too.
- **[Time and attendance](https://github.com/DockyH/dochazka-pro-mzdy)** · I extended a shift planner into a time-tracking system. Its reports served as input for payroll for several months.

## DogTrip Česko · How I lead development with AI

The test version of my dog walking planner offers 259 loops. A 2.3 km route near Brno includes over a hundred metres of mapped steps. That’s why I show known obstacles before the owner picks a walk.

I coordinate agents, work with Codex on implementation and check the result against real use cases before release. On one DogTrip build, an agent reported **79 passing tests**. Then I opened the map. A green line on a grid wouldn’t get me out of the woods. I sent it back and specified what a walker should be able to see offline.

[How I brief agents](pripady/ai.md) · [Results of an offline check](pripady/dogtrip.md)

## How I keep learning

I often teach myself new skills by taking something I can already do by hand and working out how to automate it.

I could spot the default Apache page at a glance. **How could a script tell the difference if both pages returned HTTP 200?** My [Bash example](https://github.com/DockyH/linux-server-case-study) checks the page title as well as the port and response status.

## Automation and technical examples

**[Transport documents](https://github.com/DockyH/prepravni-doklady)** · A driver loses reception after sending a photo. How can we confirm receipt on the next attempt without creating a duplicate in the office? [Python and SQLite example](https://github.com/DockyH/prepravni-doklady/blob/main/potvrzeni.py)

**[GitHub Actions](pripady/web.md)** · I automate builds, checks, backups and releases for my website and calculator. All 18 documented production runs succeeded between 17 September and 3 December 2026.

[From a Python exercise to application design](pripady/python.md) · [Work and training](katalog.md)

---

**I’m interested in teams where I can combine business analysis, application design and process automation.**  
Hana Dočekalová · [h.docekalova@docky.cz](mailto:h.docekalova@docky.cz) · [Portfolio PDF in Czech](Hana_Docekalova_portfolio.pdf)

# CLAUDE.md – Elenergi

Version 1.2 · 2026-12-18 · Kent Lundgren

Arbetsregler för repot Elenergi: Sveriges elenergiförsörjning och, längre fram, elenergianvändning. Den här filen är originalet. Gör ändringar här och höj versionsnumret.

## Mappen och Claude-projektet

- **Mappen** är den här mappen på Kents dator: `C:\Users\kentl\OneDrive\AI\Cursor\Intressen\Elenergi`. Den är kopplad till GitHub-repot `kentlundgren/Elenergi`.
- **Projektet** är Claude-projektet i molnet, [Elenergi (Claude moln projekt)](https://claude.ai/project/01a288b1-d10f-74bb-a281-163d75d664e0), med chattar, projektinstruktioner, dokument och minne. Där pekar dokumentet `claude/om-projektet.md` tillbaka hit.
- De två synkas inte. Säg alltid i vilken av dem en fil eller ändring hamnade.
- Uppdelningen följer regel 18 i Kents skill `kent-meta-regler` (claude.ai → Anpassning → Skills → kent-meta-regler).

## Begrepp

- **Elenergiförsörjning:** hur el omvandlas, produceras och tillförs, inklusive handel med andra länder.
- **Elenergianvändning:** hur el används. Blanda inte ihop den med försörjningen.
- **Energi** mäts i TWh (en miljard kWh), **effekt** i MW. Medeleffekt = energi / antal timmar.
- **LÅT (löpande årstal):** summan av de senaste tolv månaderna, även kallat rullande tolv.
- **Topplasttimmen:** timmen med högst förbrukning.

## Perioder

- Jämför LÅT med LÅT: lika långa, samma årstider och utan överlapp. Kalenderår jämförs bara med hela kalenderår.
- Skriv alltid ut start- och slutdatum och antal timmar. Kalla aldrig ett LÅT för kalenderår.
- 365 dygn är 8 760 timmar, skottår 8 784. Energiföretagens 52 veckor är 364 dygn, 8 736 timmar.
- Det senaste dygnet är ofta ofullständigt. Sluta vid senaste hela dygn, i svensk tid.

## Källor

| Källa | Ger | Tänk på |
|---|---|---|
| [Energy-Charts API](https://api.energy-charts.info/) (Fraunhofer ISE) | Tim- och kvartsvärden per kraftslag, användning och handel | Lägre totalnivå än branschens statistik. Tidsstegen skiljer: timme 2025, kvart 2026. |
| [ENTSO-E](https://www.entsoe.eu/data/statistics) | Data från systemansvariga i Europa | Publiceras nära realtid, i första hand inte avsedd som statistik. |
| [Elfakta, utforskaren](https://elfakta.com/data/elproduktion_utforskare?a=cSE&s=1) | ENTSO-E-data i diagram och tabell | Förvalet "12 månader" är 365 dygn till och med senaste dygnet. |
| [Energiföretagen, veckorapport](https://www.energiforetagen.se/globalassets/energiforetagen/statistik/kraftlaget/aktuellt-kraftlage-sverige-veckorapport.pdf#page=3) | Vecka, hittills i år och 52 veckor (tabell 1, s. 3) | Adressen byter innehåll varje vecka, ange veckan. Solkraft utan egenanvändning. |
| [SCB, månadsvis](https://www.scb.se/hitta-statistik/statistik-efter-amne/energi/tillforsel-och-anvandning-av-energi/manatlig-elstatistik-och-byten-av-elleverantor/pong/tabell-och-diagram/elforsorjning-manadsvis/) | Månad och rullande tolv månader | Preliminär. Solkraft inklusive uppskattad egenanvändning. |
| [Svenska kraftnät](https://www.svk.se/om-kraftsystemet/kraftsystemdata/elstatistik/) | Elstatistik och topplasttimmen | Källa för topplast och importnetto under den timmen. |

Två källor som bygger på samma data räknas som en. Energy-Charts bygger sannolikt på ENTSO-E (egen slutsats, siffrorna för 2025 är lika), så den prövar räkningen men inte nivån. Jämför nivån med Energiföretagen eller SCB.

## Relaterade repon

Varje repo äger sitt ämne. Hänvisa till det andra repot, kopiera inte därifrån.

**Vindkraft** äger vindkraftens ekonomi. Läs där vid frågor om lönsamhet, LCOE (Levelized Cost of Energy, kostnad per producerad energimängd), nätkostnader, ersättning till närboende eller projektkandidater. Vindkraftens produktion (TWh) och effekt (MW) i elsystemet hör hemma här i Elenergi.

- Kalkyler: [startsidan för vindkraftskalkylen](https://kentlundgren.github.io/Vindkraft/vindkraftskalkyl/)
- Repo: [kentlundgren/Vindkraft](https://github.com/kentlundgren/Vindkraft). Läs `CLAUDE.md` och `AGENTS.md` där först.
- Lokal sökväg: `C:\Users\kentl\OneDrive\AI\Cursor\Intressen\Vindkraft`
- Kalkylens resultat bygger på valda antaganden. Ange dem, och hänvisa till grundkällan för fakta.

## Arbetsgång när en uppgift eller bild granskas

1. Räkna om summor, andelar och ändringar ur uppgiftens egna tal.
2. Jämför antalet timmar med den period som anges.
3. Summera timdata för samma period och sök den period som ger uppgiftens tal.
4. Jämför nivå och förändring med minst en mer oberoende källa.
5. Leta efter saknade timvärden, särskilt före uttalanden om högsta eller lägsta timme.
6. Redovisa det som är verifierat, tolkat och okänt var för sig.

## Fallgropar

- **Solel:** ökningen 2026 var 25 % i timdata men 7 % hos Energiföretagen. Orsaken är okänd.
- **"Övrigt"** i ENTSO-E-data är inte detsamma som värmekraft i branschens statistik.
- **Andelar:** lika i MW och TWh för medeleffekt över samma timmar, men inte under en enskild timme.
- **Handel:** handel och fysiska flöden ger olika svar för enskilda timmar. Skriv vilket som avses.
- **Högsta och lägsta timme** per kraftslag inträffar vid olika tidpunkter och får inte summeras.

## Skrivande och källhänvisning

- Svenska, med förkortningar förklarade första gången.
- Källor i Harvardform enligt skillen `kent-referens` (i Claude Code: `kent-referens-skill`).
- Egna texter enligt `kent-skrivstil`, kommentarer till andras inlägg enligt `kent-respons`.
- Ange att summeringar är egna beräkningar och inte kvalitetssäkrade.
- Hitta inte på siffror eller källor. Saknas en uppgift, skriv det.

## Filer och git

- En mapp per år, till exempel `2026/`. Bilder ligger i samma mapp som texten och länkas relativt.
- Versionsrad överst: `Version X.Y · ÅÅÅÅ-MM-DD · Kent Lundgren`.
- Ange upphovsperson vid andras bilder.
- Kent granskar, committar och pushar själv i Cursor.
- Mönster att utgå från: `2026/elaret_2026_sammanfattning.md`.

## Elenergianvändning

Inte påbörjat. Lägg till källor och definitioner här när arbetet börjar.

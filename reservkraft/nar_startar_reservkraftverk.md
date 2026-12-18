# När startar reservkraftverk i Sverige?

Version 1.0 · 2026-12-18 · Kent Lundgren

Siffrorna kommer från de angivna källorna. Beräkningarna är egna och inte kvalitetssäkrade. Kontrollera mot källan före återanvändning.

## Bakgrund

Peter Wigert skrev på LinkedIn att Karlshamnsverket bara körs på timmar över marginalkostnaden (kostnaden för att producera en MWh till), ungefär 200 EUR/MWh ([Wigert, 2026a](https://lnkd.in/p/ebkdbKPm)). På min följdfråga svarade han att 200 EUR/MWh bygger på bränslepris, koldioxidpris, driftkostnad och verkningsgrad från internetkällor, och att gränsen flyttas ungefär 10 EUR/MWh när oljepriset ändras 50 USD/ton ([Wigert, 2026b](https://lnkd.in/p/eAxwqXN2)).

## Kort sagt

- **200 EUR/MWh är en rimlig storleksordning**, ungefär 2,27 kr/kWh utan moms, skatt och påslag. Min räkning ger 167–181 EUR/MWh för enbart olja och koldioxid.
- **Gränsen rör sig** med priset på olja och utsläppsrätter och med växelkursen.
- **Priset är bara ett av flera startskäl.** Karlshamnsverkets två block följer olika regler den här vintern.
- **En enskild timme avgör inte.** Verket behöver timmar på sig för att starta.

## Tre sätt att starta

| Startskäl | Vem beslutar | Anläggningar | Utlösande faktor |
|---|---|---|---|
| Marknaden | Ägaren, genom bud på elbörsen | Karlshamnsverket block 3. Block 2 utanför avtalsperioden. Öresundsverket får också producera kommersiellt. | Elpriset täcker kostnaden |
| Strategisk reserv (kraftverk som hålls utanför marknaden mot betalning) | Svenska kraftnät | Karlshamnsverket block 2, 330 MW, 16 november 2026 – 15 mars 2027 | Risk för effektbrist när marknadens bud håller på att ta slut |
| Överbelastningshantering (tidigare störningsreserven) | Svenska kraftnät | Cirka 1 350 MW kontrakterat, bland annat gasturbiner | Störning i nätet eller stort produktionsbortfall |

Källor: [Svenska kraftnät (2026a, s. 9, 11–12 och 16)](https://www.svk.se/49c81e/siteassets/om-oss/rapporter/2026/uppdrag-3.1-planering-for-ett-leveranssakert-elsystem.pdf#page=9), [Österholm (2026)](https://www.energinyheter.se/20261021/35509/karlshamnsverket-far-kontrakt-strategisk-reserv-i-vinter) och [Uniper (u.å.)](https://www.uniper.energy/sv/sverige/kraftverk-i-sverige/storningsreserven).

### Karlshamnsverket

- **Block 2** får inte bjuda ut sin el på marknaden medan det ingår i den strategiska reserven (Svenska kraftnät, 2026a, s. 7 och 19). Ett högt pris räcker alltså inte för att starta det från den 16 november.
- **Block 3**, 330 MW, har avtal om återuppbyggnadstjänst (hjälp att få igång elsystemet efter ett omfattande strömavbrott) och får också producera kommersiellt (Svenska kraftnät, 2026a, s. 11).
- **Starttid:** cirka åtta timmar från kall anläggning och cirka två timmar från varm beredskap. Lägsta effekt är 40 MW per block ([Uniper, 2024](https://www.uniper.energy/sverige/nyheter/karlshamnsverket/)).
- **Budet** läggs enligt verkets platschef till marginalkostnaden ([TT och Ny Teknik, 2022](https://nyteknik.se/energi/nytt-elprisrekord-oljeledade-kraftverket-i-karlshamn-igang-7036409)).
- Senaste starten på grund av effektbrist var vintern 2012/2013 ([Dreher Sköld, 2026](https://greenpowersweden.se/fakta/effektreserven-effektbrist-och-karlshamnsverket/)).

### Öresundsverket

Det gaseldade verket i Malmö, 448 MW, hålls i beredskap för ö-drift (att försörja Malmöregionen avskilt från övriga nätet) och får också producera kommersiellt (Svenska kraftnät, 2026a, s. 12). Det har varit otillgängligt sedan den 29 augusti och väntas tillbaka den 15 januari 2027 ([Svenska kraftnät, 2026b](https://www.svk.se/om-kraftsystemet/kraftsystemdata/information-fran-driften/)).

### Gasturbinerna

Uniper har nio gasturbiner på tillsammans drygt 600 MW. De når full effekt på 3–15 minuter och styrs av Svenska kraftnät (Uniper, u.å.). Elpriset är alltså inte det som startar dem.

## Kontrollräkning av 200 EUR/MWh

| Steg | Värde | Underlag |
|---|---:|---|
| Olja per MWh el | 0,212 ton | 70 ton per timme vid 330 MW ([Klintö, 2022](https://www.tn.se/ekonomi/20336/reservkraftverket-branner-tiotusentals-liter-olja-i-timmen/)) |
| Koldioxid per MWh el | 0,68 ton | 90 000 ton koldioxid från 28 000 ton olja år 2021 ([TT, 2022](https://www.energinyheter.se/20220113/25623/rekord-i-oljeeldning-pa-karlshamnsverket)) |
| Oljepris i Rotterdam, 18 december 2026 | 560–628 USD/ton | Högsvavlig respektive lågsvavlig fartygsolja ([OilMonster, 2026](https://www.oilmonster.com/bunker-fuel-prices/west-northern-europe/rotterdam/133)) |
| Utsläppsrätt | 82,86 EUR/ton | Terminspris 19 november 2026 ([Fathi, 2026](https://theindustryspread.com/eua-carbon-final-auction-case/)) |
| Växelkurs | 1,0711 USD/EUR, 10,583 SEK/USD | ECB:s kurser 17 december 2026, återgivna av [Smith (2026)](https://www.stl.news/us-dollar-index-today-december-17-2026-10-am-et/) |

| Resultat | Högsvavlig olja | Lågsvavlig olja |
|---|---:|---:|
| Olja, EUR/MWh | 111 | 124 |
| Koldioxid, EUR/MWh | 56 | 56 |
| **Summa, EUR/MWh** | **167** | **181** |

Till detta kommer drift, transport, rökgasrening och startkostnader, som saknas i källorna. De skulle behöva vara 19–33 EUR/MWh för att nå 200. Med månadens högsta noterade pris på lågsvavlig olja, 705 USD/ton, blir enbart olja och koldioxid 196 EUR/MWh.

**Känslighet:** 50 USD/ton ändrar kostnaden med 9,9 EUR/MWh, vilket bekräftar Wigerts tal. En ändring av utsläppsrätten med 10 EUR/ton ger 6,8 EUR/MWh.

**Antagande:** priset på fartygsolja får stå för verkets eldningsolja. Vad Uniper faktiskt betalar är okänt.

**I svenska kronor:** 200 EUR/MWh × 11,34 SEK/EUR = 2 267 SEK/MWh = 2,27 kr/kWh.

## Hur ofta är priset över 200 EUR/MWh?

Egen summering av timpriser i elområde 4, där Karlshamn ligger ([Fraunhofer ISE, 2026a](https://api.energy-charts.info/price?bzn=SE4&start=2025-12-18&end=2026-12-18)). Kvartspriser är omräknade till timmedel.

| Period | Timmar | Medelpris, EUR/MWh | Timmar över 200 | Andel |
|---|---:|---:|---:|---:|
| 1–15 november 2026 | 360 | 260 | 272 | 76 % |
| 16–30 november 2026 | 360 | 216 | 208 | 58 % |
| 1–17 december 2026 | 408 | 223 | 215 | 53 % |
| LÅT (löpande årstal), 18 december 2025 – 17 december 2026 | 8 760 | – | 1 043 | 12 % |

Den 16 november gick block 2 in i den strategiska reserven. Därefter kan bara block 3 svara på priset.

## Ett exempel: 5 januari 2026

Ett av blocken startade på grund av höga priser ([TT, 2026](https://finanstid.se/hogt-elpris-triggar-igang-karlshamnsverket)). Timpriset i elområde 4 var i medeltal 140 EUR/MWh, högst 228, och över 200 under bara fyra timmar (Fraunhofer ISE, 2026a).

Produktionen i gruppen "Others" steg från cirka 1 160 MW på natten till omkring 1 700 MW under större delen av dagen ([Fraunhofer ISE, 2026b](https://api.energy-charts.info/public_power?country=se&start=2025-12-18&end=2026-12-18)). Gruppen rymmer flera slags kraftverk, så ökningen kan inte knytas till Karlshamn. Den talar ändå för att värmekraft går i sammanhängande pass och inte timme för timme. Olja och utsläppsrätter kan ha haft andra priser i januari än i december.

## Verifierat, tolkat och okänt

**Verifierat mot källa**

- Block 2 får inte sälja på marknaden under avtalsperioden. Block 3 får det.
- Öresundsverket har stått stilla sedan slutet av augusti.
- Wigerts känslighetstal, 10 EUR/MWh per 50 USD/ton.
- 299 GWh på 720 timmar är 415 MW i medeleffekt.

**Min tolkning**

- 200 EUR/MWh är ett rimligt riktvärde, inte en fast gräns.
- Ägaren väger troligen priset över hela körningen mot startkostnaden, eftersom starten tar timmar.

**Okänt**

- Unipers verkliga bud och startkostnad.
- Hur många timmar respektive block gick i november.
- Vilka anläggningar Wigerts 299 GWh och 469 MW omfattar.
- Om gasturbinernas avtal uttryckligen förbjuder försäljning på marknaden. Det framgår inte av de lästa källorna.

## Källor

Dreher Sköld, N. (2026) 'Effektreserven, effektbrist och Karlshamnsverket', *Green Power Sweden*, 6 november. Tillgänglig: <https://greenpowersweden.se/fakta/effektreserven-effektbrist-och-karlshamnsverket/> (Hämtad: 2026-12-18). *(Skiljer prisstyrda starter från effektbrist. Utgivaren är en branschorganisation för bland annat vindkraft.)*

Fathi, A. (2026) 'EUA carbon to €86: the final-auction case', *The Industry Spread*, 20 november. Tillgänglig: <https://theindustryspread.com/eua-carbon-final-auction-case/> (Hämtad: 2026-12-18). *(Ger priset på utsläppsrätter i kontrollräkningen.)*

Fraunhofer ISE (2026a) *Energy-Charts API: elpris i elområde 4*. Tillgänglig: <https://api.energy-charts.info/price?bzn=SE4&start=2025-12-18&end=2026-12-18> (Hämtad: 2026-12-18). *(Underlag för antalet timmar över 200 EUR/MWh.)*

Fraunhofer ISE (2026b) *Energy-Charts API: elproduktion i Sverige*. Tillgänglig: <https://api.energy-charts.info/public_power?country=se&start=2025-12-18&end=2026-12-18> (Hämtad: 2026-12-18). *(Visar hur gruppen "Others" ökade den 5 januari 2026.)*

Klintö, C. (2022) 'Reservkraftverket bränner tiotusentals liter olja – i timmen', *Tidningen Näringslivet*/TT, 29 augusti. Tillgänglig: <https://www.tn.se/ekonomi/20336/reservkraftverket-branner-tiotusentals-liter-olja-i-timmen/> (Hämtad: 2026-12-18). *(Ger oljeförbrukningen per block vid full effekt.)*

OilMonster (2026) *Rotterdam Bunker Prices*, 18 december. Tillgänglig: <https://www.oilmonster.com/bunker-fuel-prices/west-northern-europe/rotterdam/133> (Hämtad: 2026-12-18). *(Ger oljepriset i kontrollräkningen. Sidan uppdateras löpande.)*

Smith, M. (2026) 'U.S. Dollar Index Today – Dec. 17, 2026', *STL.News*, 17 december. Tillgänglig: <https://www.stl.news/us-dollar-index-today-december-17-2026-10-am-et/> (Hämtad: 2026-12-18). *(Återger Europeiska centralbankens, ECB:s, växelkurser.)*

Svenska kraftnät (2026a) *Planering för ett leveranssäkert elsystem: Uppdrag 3.1 i Svenska kraftnäts regleringsbrev för 2026*, 2 juni. Tillgänglig: <https://www.svk.se/49c81e/siteassets/om-oss/rapporter/2026/uppdrag-3.1-planering-for-ett-leveranssakert-elsystem.pdf> (Hämtad: 2026-12-18). *(Huvudkälla för reglerna, ordningen mellan reserverna och blockens olika avtal.)*

Svenska kraftnät (2026b) *Information från driften*, vecka 51, 14 december. Tillgänglig: <https://www.svk.se/om-kraftsystemet/kraftsystemdata/information-fran-driften/> (Hämtad: 2026-12-18). *(Aktuell status för Öresundsverket och den strategiska reserven. Sidan uppdateras löpande.)*

TT (2022) 'Rekord i oljeeldning på Karlshamnsverket', *Energinyheter*, 13 januari. Tillgänglig: <https://www.energinyheter.se/20220113/25623/rekord-i-oljeeldning-pa-karlshamnsverket> (Hämtad: 2026-12-18). *(Ger olja och koldioxid för 2021, som används för utsläppen per ton olja.)*

TT (2026) 'Högt elpris triggar igång Karlshamnsverket', *Finanstid*, 5 januari. Tillgänglig: <https://finanstid.se/hogt-elpris-triggar-igang-karlshamnsverket> (Hämtad: 2026-12-18). *(Exempel på en start som styrdes av priset.)*

TT och Ny Teknik (2022) 'Nytt elprisrekord – oljeledade kraftverket i Karlshamn igång', *Ny Teknik*, 16 augusti. Tillgänglig: <https://nyteknik.se/energi/nytt-elprisrekord-oljeledade-kraftverket-i-karlshamn-igang-7036409> (Hämtad: 2026-12-18). *(Platschefen beskriver hur verket bjuder till marginalkostnad.)*

Uniper (2024) *Karlshamnsverket*, 15 mars. Tillgänglig: <https://www.uniper.energy/sverige/nyheter/karlshamnsverket/> (Hämtad: 2026-12-18). *(Ägarens uppgifter om starttider och lägsta effekt.)*

Uniper (u.å.) *Störningsreserven*. Tillgänglig: <https://www.uniper.energy/sv/sverige/kraftverk-i-sverige/storningsreserven> (Hämtad: 2026-12-18). *(Ägarens uppgifter om gasturbinernas antal, effekt och starttid.)*

Wigert, P. (2026a) Inlägg på LinkedIn. Tillgänglig: <https://lnkd.in/p/ebkdbKPm>. *(Utgångspunkten för kontrollräkningen. Återgivet efter skärmbild, eftersom LinkedIn inte kan öppnas automatiskt.)*

Wigert, P. (2026b) Svar till Kent Lundgren på LinkedIn. Tillgänglig: <https://lnkd.in/p/eAxwqXN2>. *(Preciserar antagandena och känsligheten för oljepriset. Återgivet efter skärmbild.)*

Österholm, T. (2026) 'Karlshamnsverket får kontrakt för strategisk reserv i vinter', *Energinyheter*, 21 oktober. Tillgänglig: <https://www.energinyheter.se/20261021/35509/karlshamnsverket-far-kontrakt-strategisk-reserv-i-vinter> (Hämtad: 2026-12-18). *(Avtalsperioden och effekten för block 2.)*

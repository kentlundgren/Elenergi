# Elenergi

Version 1.5 · 2026-12-18 · Kent Lundgren

Sammanställningar om Sveriges elenergiförsörjning och, längre fram, elenergianvändning. Siffrorna kommer från de källor som anges i varje dokument. Egna summeringar är inte kvalitetssäkrade, så kontrollera mot källan före återanvändning.

## Innehåll

| Fil eller mapp | Beskrivning |
|---|---|
| [2026/](./2026/) | Elåret 2026 jämfört med 2025: [sammanfattning](./2026/elaret_2026_sammanfattning.md) och [diagram](./2026/Elaret_2026_01.jpg) |
| [reservkraft/](./reservkraft/) | [När startar reservkraftverk?](./reservkraft/nar_startar_reservkraftverk.md) Karlshamnsverket, övriga reserver och gränsen 200 EUR/MWh |
| [CLAUDE.md](./CLAUDE.md) | Arbetsregler: begrepp, perioder, källor och arbetsgång |
| [AGENTS.md](./AGENTS.md) | Vägvisare till CLAUDE.md för andra AI-verktyg |

## Relaterade repon

- [Vindkraft](https://github.com/kentlundgren/Vindkraft): vindkraftens ekonomi, med en [interaktiv vindkraftskalkyl](https://kentlundgren.github.io/Vindkraft/vindkraftskalkyl/). Elenergi handlar om elsystemet som helhet, Vindkraft om vad vindkraften kostar och ger.

## Tre ställen för Elenergi

| | Mappen Elenergi | Repot Elenergi på GitHub | Claude-projektet [Elenergi (Claude moln projekt)](https://claude.ai/project/01a288b1-d10f-74bb-a281-163d75d664e0) |
|---|---|---|---|
| **Var** | På Kents dator | På github.com | På Kents Claude-konto, i molnet |
| **Vad** | Filerna som redigeras, och hela versionshistoriken (git) i den dolda undermappen `.git` | En kopia av filerna och historiken, så som de såg ut vid senaste push | Chattar, projektinstruktioner, dokument och minne |
| **Används via** | Cursor och Claude Code | Webbläsaren, och Cursor vid push och pull | Claude-appen och claude.ai |
| **Uppdateras när** | En fil sparas | Kent pushar från Cursor | Kent chattar eller ändrar i projektet |

Mappen och repot på GitHub innehåller **samma filer** och hålls lika med push och pull. Claude-projektet är **något annat** och synkas inte med någon av dem. En chatt i projektet når mappen bara när den är kopplad till chatten.

Uppdelningen följer **regel 18, "Claude-molnprojekt och lokal mapp om samma sak"**, i Kents egen skill `kent-meta-regler` (claude.ai → Anpassning → Skills → kent-meta-regler). Regeln finns för att hålla isär mappar på datorn och Claude-projekt i molnet:

- **"Mappen"** betyder alltid den lokala mappen, och **"projektet"** betyder alltid Claude-projektet i molnet.
- Claude-projektet får tillägget "(Claude moln projekt)" i namnet. Mappen behåller sitt namn.
- Båda hänvisar till varandra: [CLAUDE.md](./CLAUDE.md) i mappen och `claude/om-projektet.md` i projektet.

## Så går en ändring från datorn till GitHub

```
Redigera och spara  →  commit              →  push
(mappen)               (git, på datorn)       (GitHub)
```

- **Git** är programmet som sparar versioner på datorn. **GitHub** är webbplatsen dit versionerna skickas.
- En sparad fil syns inte på GitHub förrän den är både committad och pushad.
- **Pull** går åt andra hållet: ändringar på GitHub hämtas till mappen.
- Mappen ligger i OneDrive, som synkar filerna för sig. Det har inget med GitHub att göra.

## Är jag på rätt ställe?

1. **I Cursor:** stämmer den öppnade mappen med den lokala sökvägen under Repo?
2. **På GitHub:** står det `kentlundgren/Elenergi` överst, och är grenen `main`?
3. **I Claude:** står projektet *Elenergi (Claude moln projekt)* vid chatten, och är rätt mapp kopplad?

## Repo

- GitHub: <https://github.com/kentlundgren/Elenergi>
- Lokal sökväg: `C:\Users\kentl\OneDrive\AI\Cursor\Intressen\Elenergi`

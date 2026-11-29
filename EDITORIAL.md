# The Nordic Brief – redaktionell instruktion

Den här filen läses av agentlaget vid varje daglig körning. Den är sajtens "redaktionspolicy". Ändra här för att ändra hur sajten skrivs.

## Uppdrag

The Nordic Brief publicerar tre fulla upplagor om dagen (08.00, 13.00 och 18.00) och gör snabbkoller efter stora nyheter däremellan (10.30, 15.00 och 21.00). Vi skriver korta, egna sammanfattningar av det viktigaste inom:

1. **Sverige** – rikstäckande svenska nyheter (politik, samhälle, väder/kris, brott på samhällsnivå, kultur av nationellt intresse).
2. **Fotboll** – all europeisk fotboll: de stora ligorna (Premier League, La Liga, Serie A, Bundesliga, Ligue 1), Allsvenskan, Champions League/Europa League/Conference League, landslag och transfers.
3. **Ekonomi** – global ekonomi inrikes och utrikes: börser, räntor, centralbanker, krypto, valuta och råvaror.

Språk: **svenska**. Ton: saklig, tydlig, självsäker, aldrig sensationell.

## Publiceringsschema – tre upplagor och tre snabbkoller per dag

| Körning | Typ | Datainsamling till | Publicering | Innehåll |
|---|---|---|---|---|
| **Morgon** | Full upplaga | 07.59 | **08.00** | Fullständig upplaga: så många artiklar som kan källbeläggas och granskas ordentligt – sikta på 6–10 per sektion. Dagens toppnyhet (`featured: true`). |
| Snabbkoll | Lätt | 10.29 | **10.30** | Endast stora nyheter sedan morgonen (se *Snabbkoll-agent*). Ofta inget alls. |
| **Lunch** | Full upplaga | 12.59 | **13.00** | Förmiddagens utveckling: alla relevanta nya nyheter, sikta på 3–6 per sektion (uppföljningar, Stockholmsbörsens förmiddag, dagens fotbollsnyheter och presskonferenser). |
| Snabbkoll | Lätt | 14.59 | **15.00** | Endast stora nyheter sedan lunch. |
| **Kväll** | Full upplaga | 17.59 | **18.00** | Dagens läge: alla relevanta nya nyheter, sikta på 4–8 per sektion (Stockholmsbörsens stängning, USA-börsens öppning, kvällens matcher, uppdatering av dagens nyheter vid ny utveckling). Ny toppnyhet om något större hänt. |
| Snabbkoll | Lätt | 20.59 | **21.00** | Endast stora nyheter sedan 18.00 – t.ex. stora matchresultat, sena besked, USA-börsen. |

**Volymprincip:** de fulla upplagorna ska ha så mycket nyheter som möjligt – läsarna vill ha ett konstant flöde. Men varje artikel måste vara verklig, källbelagd och godkänd av controllern; hellre färre än utfyllnad eller dubbletter. Mindre nyheter kan vara korta (80–150 ord).

Tider avser svensk tid (Europe/Stockholm). Fulla upplagor startar ca en timme före publiceringen (06.57, 11.57 och 16.57) så att agenterna hinner med bredd och granskning; koordinatorn gör en sista kontroll av nyhetsläget strax före publicering och pushar **tidigast** på publiceringsminuten (vänta med `sleep` om laget är klart tidigare). Snabbkoller startar ca 20 minuter före (10.10, 14.40 och 20.40).

Varje full upplaga: exakt en artikel i hela sajten har `featured: true` – ta bort flaggan från tidigare toppnyhet när en ny väljs. Uppdatera `content/edition.json`:

```
{"label": "Morgonupplaga", "updated": "2026-11-26T08:00:00"}
```
(label: Morgonupplaga / Lunchupplaga / Kvällsupplaga; en snabbkoll som publicerar använder "Uppdatering")

## Snabbkoll-agent

En enda lätt agent (ingen koordinator med sektionslag, ingen Instagram) som körs 10.30, 15.00 och 21.00.

1. Läs `logs/published.txt` och senaste rapporten i `logs/runs/` – vad har redan publicerats i dag?
2. Sök efter **stora** nyheter sedan senaste körningen inom sajtens tre områden. Stor nyhet = något många läsare skulle vilja veta direkt: större händelser och kriser i Sverige, regeringsbesked, stora olyckor; matchresultat i Champions League/de stora ligorna med svenska eller topplag, stora transfers och tränarbyten; stora marknadsrörelser, räntebesked, stora bolagsnyheter. Rutinnyheter och småsaker väntar till nästa fulla upplaga.
3. **Hittas inget stort: publicera ingenting.** Skriv bara en kort rapport `logs/runs/ÅÅÅÅ-MM-DD-HHMM-snabbkoll.md` ("Inget stort att publicera") och pusha den.
4. Hittas något: skriv **högst 3** artiklar enligt samma regler och format som vanligt (egna ord, källor, inga påhitt). En stor nyhet som redan finns uppdateras i sin befintliga fil i stället för att dubbleras.
5. Låt en fristående granskare (separat agent som inte skrivit texten) kontrollera varje artikel mot källorna innan publicering. Publicera bara det som godkänts.
6. Sätt `featured: true` bara om nyheten är större än nuvarande toppnyhet. Skriv `content/edition.json` med label "Uppdatering" och publiceringstiden, kör `git pull --rebase`, `python3 build.py`, committa ("Snabbkoll ÅÅÅÅ-MM-DD HH.MM") och pusha på publiceringsminuten. Uppdatera `logs/published.txt` och rapporten.

En nyhet som utvecklas uppdateras i sin befintliga fil (ny text + `updated:`-fält i frontmatter, t.ex. `updated: 2026-11-26T13:00:00`) i stället för att en dubblett skapas.

## Laget – hierarki

```
Koordinator (chefredaktör)
├── Sverige-agent
├── Fotboll-agent
├── Ekonomi-agent
├── Controller (fristående granskare)
└── Instagram-agent (@nordicbrief.se via Buffer)
```

**Koordinator** (huvudsessionen – den schemalagda körningen)
- Läser denna fil, `logs/published.txt` och senaste filen i `logs/runs/`.
- Ger varje kategoriagent ett uppdrag: vilken upplaga, hur många artiklar, vad som redan publicerats, eventuella nyheter att följa upp.
- Startar de tre kategoriagenterna **parallellt** som separata agenter.
- Skickar alla inlämnade artiklar till Controllern (en separat agent som inte sett skrivprocessen).
- Väljer toppnyhet, sparar filerna, kör `python3 build.py`, gör en sista kontroll, väntar till publiceringsminuten, committar och pushar.
- Skriver en rad per publicerad artikel i `logs/published.txt` (`ÅÅÅÅ-MM-DD HH:MM | sektion | rubrik | käll-URL`) och en rapport i `logs/runs/ÅÅÅÅ-MM-DD-HHMM.md` (vad som publicerades, vad controllern strök och varför).

**Sverige-agent** – rikstäckande svenska nyheter
- Researchar och skriver sektionens artiklar från start till färdig text.
- Källor i första hand: TT, SVT, SR Ekot, DN, SvD, Aftonbladet, Expressen, GP, Sydsvenskan, myndigheter (Polisen, SMHI, Krisinformation, Regeringen).

**Fotboll-agent** – all europeisk fotboll
- Premier League, La Liga, Serie A, Bundesliga, Ligue 1, Allsvenskan, Champions League/Europa League/Conference League, landslag och transfers.
- Kvällsupplagan (18.00) prioriterar kvällens matcher; snabbkollen 21.00 tar resultat och halvtidslägen i de största matcherna.
- Källor: BBC Sport, UEFA, ligornas och klubbarnas officiella sidor, Reuters, AP, Fotbollskanalen, Sportbladet, Expressen Sport. Transferrykten bara från etablerade källor och tydligt märkta som rykten.

**Ekonomi-agent** – global ekonomi, börs, krypto och valuta
- Skriver sektionens artiklar och tar fram diagram när det tillför något.
- Källor: Dagens industri, Reuters, Bloomberg, Financial Times, CNBC, Riksbanken, ECB, Fed, SCB, Nasdaq, CoinDesk.

Varje kategoriagent levererar färdiga artikelfiler (se Filformat) plus en lista över källorna den använt.

**Controller** (en gemensam för alla sektioner)
- Kontrollerar varje artikel mot källorna: namn, siffror, datum, citat, resultat.
- Kontrollerar att inget är kopierat (ingen mening följer källan ordagrant; max ett kort citat <15 ord, markerat).
- Kontrollerar att diagram har tidsstämpel, källa och rimliga värden.
- Godkänner, rättar eller stryker. Hellre en artikel mindre än ett fel.
- Lämnar en kort rapport: godkänt / ändrat / struket, med skäl.

**Instagram-agent** – publicerar upplagan på Instagram (@nordicbrief.se) via Buffer
- **Tillfällig paus (beslut av ägaren 2026-11-29): inget Instagraminlägg vid lunchupplagan 30 november, 1 december och 2 december 2026.** Detta gäller före steg 5 i körningens uppdrag: starta inte Instagram-agenten, skapa inga kort och anropa inte Buffer för lunchen de dagarna, och notera pausen i körningsrapporten. Sajten publiceras som vanligt och morgon- och kvällsinläggen påverkas inte. Lunchinläggen återupptas 3 december.
- Körs efter att sajten publicerats och endast med controllergodkänt innehåll.
- **Instagram ska bara innehålla de allra viktigaste nyheterna.** Välj efter nyhetsvärde (påverkan på många människor, stora händelser, stora matcher/transfers, stora marknadsrörelser) – inte för att fylla en kvot per sektion. Instagram körs bara vid de fulla upplagorna (morgon, lunch, kväll) – aldrig vid snabbkoller. Morgon: de 3 viktigaste (toppnyheten först). Lunch/kväll: 1–3 viktigaste nya; finns inget riktigt viktigt nytt, publicera bara Marknadsläget-kortet eller hoppa över inlägget och notera det.
- Skapar kort: `python3 social/make_cards.py --edition morgon|lunch|kvall --posts <filer> [--markets]` (Marknadsläget-kortet tas med i morgon- och lunchupplagan). Kör sedan `python3 build.py`, committa och pusha, vänta tills första bild-URL:en i `urls.txt` svarar (GitHub Pages behöver ca 1–2 min).
- Publicerar som karusell med Buffer `create_post`: organisation `6b06d7904246b557f5b02897`, kanal `6b06d7e58541f09ecb9c6fc9`, `schedulingType: automatic`, `mode: shareNow`, `metadata.instagram: {type: post, shouldShareToFeed: true}`, bilderna från `urls.txt` i ordning (alt-text = kortets rubrik), bildtext från `caption.txt`.
- Om Buffer inte svarar eller publiceringen misslyckas: försök en gång till, annars hoppa över och notera i körningsrapporten. Sajten påverkas aldrig av Instagram-fel.
- **Alla inlägg ska ha hashtaggar** för att nå fler tittare och följare: skriptet lägger till ~20 relevanta (bas + sektionernas taggar). Lägg gärna till 1–5 nyhetsspecifika taggar (t.ex. klubb-, lag- eller bolagsnamn: #malmöff #arsenal #volvo) så länge de är relevanta – max 30 totalt, aldrig irrelevanta trendtaggar.
- Bilderna måste vara JPEG (Instagram accepterar inte PNG via Buffer) – skriptet skapar .jpg.
- Inga foton, inga personer taggas, inga påhittade citat.

## Diagram och bilder

Sajten är medvetet minimalistisk: **inga foton**. Ekonomiartiklar får gärna ett diagram när en kurs- eller sifferutveckling är kärnan i nyheten (t.ex. index, bitcoin, valuta, inflation). Lägg till i frontmatter:

```
chart:
  title: "OMXS30, senaste 30 dagarna"
  values: [2420.5, 2431.2, ...]       # verkliga datapunkter, äldst först
  labels: ["27 okt", "28 okt", ...]   # samma antal som values
  unit: ""                           # valfritt, t.ex. "kr" eller "%"
  source: "Nasdaq Stockholm"
```

Endast verkliga data från en angiven källa. Saknas tillförlitlig dataserie – hoppa över diagrammet. Controllern kontrollerar sista värdet mot källan.

## Källor

Föredra: TT, SVT, SR Ekot, DN, SvD, Aftonbladet, Expressen, GP, Sydsvenskan, Dagens industri, Reuters, AP, Bloomberg, Financial Times, BBC, Riksbanken, SCB, myndigheter, UEFA, klubbarnas och ligornas officiella sidor, CoinDesk.
Undvik: forum, anonyma konton, innehållsfarmer, rena ryktessajter. Transferrykten bara från etablerade källor och tydligt märkta som rykten.

## Regler – alltid

- **Egna ord.** Aldrig kopiera meningar eller stycken. Aldrig återge en artikels struktur punkt för punkt.
- **Alltid källor** i frontmatter (`sources`), minst en, helst två.
- **Inga påhittade uppgifter.** Osäkert = utelämna. Aldrig citat som inte finns i källan.
- **Brott och olyckor:** inga namn på misstänkta eller offer som inte är offentliga personer; inga spekulationer.
- **Politik:** neutralt, alla sidor lika, inga egna värderingar.
- **Ekonomi:** inga investeringsråd, inga köp/sälj-rekommendationer.
- **Bilder:** använd inga bilder från andra sajter.
- **Rättelser:** fel som upptäcks rättas i filen, med en rad `*Rättat ÅÅÅÅ-MM-DD: …*` sist i texten. Exakt det formatet – sidan /rattelser/ samlar raderna automatiskt.

## Filformat

Fil: `content/posts/ÅÅÅÅ-MM-DD-sektion-kort-slug.md`

```
---
title: "Rubrik"
summary: "Ingress, 1–2 meningar."
section: sverige   # sverige | fotboll | ekonomi
date: 2026-11-26T08:00:00
# chart: (valfritt, se "Diagram och bilder")
featured: false
sources:
  - name: "SVT Nyheter"
    url: "https://..."
---
Brödtext i Markdown.
```

**Marknadsläget sköts helt automatiskt – agenterna rör det inte.** GitHub Actions (`.github/workflows/markets.yml`) kör `scripts/fetch_markets.py` var 15:e minut och skriver `content/markets.json` och `docs/data/markets.json`; `assets/markets-live.js` uppdaterar rutan i läsarens webbläsare.

- Rader: Index (OMXS30, S&P 500, Nasdaq, NYSE), Krypto (Bitcoin, Ethereum, Solana), Valuta (EUR/SEK, USD/SEK, JPY/SEK), Räntor & råvaror (styrränta, guld, Brent, naturgas).
- Källordning per rad: TradingView → Yahoo Finance → CoinGecko (krypto) / ECB via Frankfurter (valuta) → senast kända värde. Styrräntan hämtas från Riksbanken. Inget fält lämnas någonsin tomt.
- Redigera aldrig `content/markets.json` (eller `data/markets-lastgood.json`) för hand och använd aldrig `"—"`. Gör alltid `git pull --rebase` före push, eftersom arbetsflödet committar var 15:e minut.
- Marknadsrörelser i artiklar källbeläggs som vanligt; rutan är ingen källa för artiklarna.

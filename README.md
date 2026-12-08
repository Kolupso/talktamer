# TalkTamer

TalkTamer er en webapp, der styrer talerliste og taletid ved debatter. Den er bygget til SF Ungdom, som bruger den, når de holder fx landsmøde.

Når mange gerne vil på talerstolen, skal det være nemt at se, hvem der er den næste, og hvor lang tid der er tilbage. Det klarer TalkTamer, så dirigenten kan koncentrere sig om debatten.

## Tre vinduer

| Vindue | Til hvem | Hvad det viser |
|---|---|---|
| `/manager` | Dirigenten | Styring af debat, talerliste, regler og nedtælling |
| `/waiting` | Salen | Talerlisten, som opdateres live |
| `/countdown` | Taleren | Nedtælling, der skifter til gul og rød, når tiden er ved at løbe ud |

Alle tre vinduer kræver login.

## Regler for rækkefølgen

Som udgangspunkt taler man i den rækkefølge, man har skrevet sig på. Dirigenten kan slå disse regler til og fra for hver debat:

1. **Førstegangstalere først.** De, der ikke har talt endnu i debatten, kommer før dem, der har.
2. **Skiftevis køn.** Kvinder og nonbinære skiftes så vidt muligt med mænd. Hvis regel 1 også er slået til, har den førsteprioritet.
3. **Fjernede talere bliver stående.** De vises overstreget på listen og springes over.

De to øverste på listen er altid låst, så ingen bliver overhalet, lige før de skal på.

## Andre funktioner

- Forskellig taletid til førstegangstalere og andre talere
- Import af talere fra CSV eller Excel og download af hele registret
- Et skøn over, hvor lang tid der er tilbage af debatten
- Statistik over debatterne til Excel

## Teknik

- **Frontend:** React, TypeScript og Vite
- **Database, login og live-opdatering:** Supabase (PostgreSQL)
- **Hosting:** Cloudflare Pages

To valg, der er værd at kende, hvis du læser koden:

- **Nedtællingen er gemt som tilstand.** Databasen gemmer, hvornår uret blev startet, og hvor meget tid der er brugt. Hvert vindue regner selv resten ud, så skærmene følges ad.
- **Rækkefølgen beregnes ét sted.** Reglerne ligger i [`src/lib/ordering.ts`](src/lib/ordering.ts) som en ren funktion med tilhørende tests.

## Kom i gang

Du skal bruge Node 22 og et projekt i [Supabase](https://supabase.com).

1. Kør filerne i `supabase/migrations` i nummerorden i Supabases SQL Editor.
2. Opret en bruger med e-mail og adgangskode under Authentication i Supabase.
3. Kopiér `.env.example` til `.env`, og udfyld projektets URL og offentlige nøgle.
4. Installér og start appen:

   ```
   npm install
   npm run dev
   ```

Kør testene med `npm test`.

Filen med talere skal have kolonnerne `name` og `gender`, hvor `gender` er `man`, `woman` eller `enby`.

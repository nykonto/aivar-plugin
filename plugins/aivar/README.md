# aivar — AIVAR-saker fra Claude

Kobler Claude til byggesakene i AIVAR: søk saker, les saksgrunnlag, oppdater
tema-kort og håndter vedlegg i saksmappa på Google Drive.

Pluginen bærer bare tilkoblingen. Verktøyene ligger på serveren
(`/api/mcp` i plattformen) og hentes ved tilkobling, så tool-flaten kan endres
ved deploy uten at pluginen røres. Fagvurderingen gjøres av skillene i din egen
Claude — pluginen inneholder ingen.

## Hva du trenger

Én verdi: `api_token`, samme som `AIVAR_API_TOKEN` i Railway. Claude spør om den
ved installasjon. Den er `sensitive`, så verdien lagres i sikker lagring
(Keychain / `~/.claude/.credentials.json`) — ikke i `settings.json` og ikke i git.

Server-URL-en står fast i `.mcp.json`. Den var tidligere `${user_config.base_url}`,
men claude.ai løser ikke opp `${user_config.*}` — den sender malstrengen rå inn i
connector-dialogen, som da avviser den med «URL must start with 'https'».

## Installasjon

**Claude Code:**

```bash
claude plugin marketplace add nykonto/aivar-plugin
claude plugin install aivar@konsulent-as
```

Markedsplassen heter `konsulent-as` (fra `marketplace.json`), ikke det samme som
repoet — derfor `@konsulent-as` og ikke `@aivar-plugin`.

**Cowork / claude.ai:** Customize → Plugins → Add marketplace →
`nykonto/aivar-plugin`, så Install på `aivar`.

Bruk «Add custom connector» i stedet er ikke mulig: den dialogen tar bare navn,
URL og OAuth Client ID/Secret, og har ikke noe felt for bearer-token.

## Verktøy

| Verktøy | Gjør |
|---|---|
| `sok_saker` | Finn saker på saksnummer, adresse, kommune eller kundenavn |
| `hent_sak` | Les én sak. Uten `deler`: en kort oversikt. Med `deler`: sak, plan, kartlag, kapitler, punkter, henvendelser, dokumenter, sakskjede, brevtekst, filer, historikk |
| `oppdater_kort` | Skriv fakta inn i ett kapittel |
| `hent_fil` | Innholdet i ett vedlegg (tekst som tekst, bilder som bilde, ellers Drive-lenke) |
| `last_opp_fil` | Legg en fil i saksmappa |
| `registrer_dokument` | Registrer et dokument laget i saken (Claude Docs, artefakt, Drive, Gmail, chat) med type, status og rev. Samme lenke oppdaterer raden. Bare lenke og metadata, aldri innhold |

Tabellen viser de mest brukte. Serveren leverer 24 verktøy, og klienten henter
listen ved tilkobling. `les_saksgrunnlag`, `list_filer` og `les_dokumenter` er
erstattet av `hent_sak` med `deler`.

Kort oppdatert herfra får `oppdatert_av = 'mcp'`, så endringer utenfra er til å
skille fra manuelle i saksbildet.

Utenfor verktøyflaten med vilje: e-postsending, statusendring, «merk som betalt»
og sletting. De gjøres i plattformen.

## Hvis tilkoblingen feiler

**`401` ved tilkobling.** Tokenet ble ikke substituert, eller det er feil.
Sjekk at `api_token` er identisk med `AIVAR_API_TOKEN` i Railway.

**`401` bare i Cowork/claude.ai, mens Claude Code virker.** Da honorerer ikke
den runtimen `${user_config.*}` i `headers`. Dokumentert form der er
miljøvariabel, så bytt headeren i `.mcp.json` til

```json
"Authorization": "Bearer ${AIVAR_API_TOKEN}"
```

og sett `AIVAR_API_TOKEN` som miljøvariabel i den flaten.

**Tilkobling henger eller tidsavbrytes.** Claude kobler til fra Anthropics
skyinfrastruktur, ikke fra maskinen din. `base_url` må være offentlig
tilgjengelig — en server som bare er synlig på et internt nettverk virker ikke.

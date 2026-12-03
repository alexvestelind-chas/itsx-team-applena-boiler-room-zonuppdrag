# Team Äpplena

Dokumentation, konfiguration och rapporter från teamets arbete i ITSX26 Kurs 2 (infrastruktur och nätverksgrunder). Miljön består av fyra zoner (klient, DMZ, app, databas) där varje zon bara får nå nästa. Brandväggen är nftables, loggarna samlas centralt och larm hanteras i Wazuh.

> **Status:** Klar för granskning · **Senast uppdaterad:** [2026-12-03] · **Team:** Äpplena

---

## Läsanvisning

Du behöver inte läsa allt. Välj väg efter vad du vill veta.

| Jag vill... | Börja här | Läs sedan |
|---|---|---|
| Förstå hur teamet arbetar | `Teamöverenskommelse.md` | `AI-loggning/metodbilaga-elev-39.md` |
| Förstå nätet och vem som får prata med vem | `dokument/adressplan-flodestabell-teamnat.md` | `filer/zon-alex-v.nft` |
| Förstå vad som loggas och varför | `dokument/loggkallekarta-alex-v.md` | `dokument/loggstrategi-v5-*` |
| Se vad som är härdat och hur det kontrolleras | `dokument/hardningslista-elev-39.md` | `rapporter/hardningsrapport-elev-39.md` |
| Följa hur en händelse blir ett larm | `rapporter/korrelationstabellen.md` | `dokument/playbooks/` |
| Veta varför vi valde som vi gjorde | `dokument/beslutsunderlag.md` | `dokument/policy-elev-39/` |

**Rekommenderad ordning för den som läser allt:**

1. Teamöverenskommelse (arbetssätt och ansvar)
2. Adressplan och flödestabell (vad nätet ser ut som och vad som tillåts)
3. Brandväggsreglerna i `filer/` (hur flödena genomförs)
4. Loggkällekarta och loggstrategi (vad som samlas in)
5. Härdningslista och härdningsrapport (vad som är gjort och bevisat)
6. Korrelationstabell och playbooks (hur larm tolkas och hanteras)
7. Test (hur vi kontrollerar att det fungerar)
8. AI-loggar och metodbilaga (hur AI har använts och kontrollerats)

**Filnamn:** Namnen följer mönstret `<innehåll>-<författare eller zon>.md`. Suffixen `elev-NN` och `alex-v` visar vem som ansvarar för filen. `v5` i loggstrategierna anger version.

---

## Innehållsförteckning

### `dokument/`: planering, beslut och strategi

| Fil | Innehåll |
|---|---|
| [`adressplan-flodestabell-teamnat.md`](dokument/adressplan-flodestabell-teamnat.md) | Adressplan för teamets nät och flödestabellen (F-flöden). Utgångspunkt för både molnbrandvägg och nftables |
| [`beslutsunderlag.md`](dokument/beslutsunderlag.md) | Underlag och motiveringar till teamets beslut |
| [`hardningslista-elev-39.md`](dokument/hardningslista-elev-39.md) | Lista över härdningsåtgärder |
| [`loggkallekarta-alex-v.md`](dokument/loggkallekarta-alex-v.md) | Karta över loggkällor: vilka loggar som finns och vad de svarar på |
| `loggstrategi-v5-elev-07.md` | Loggstrategi, version 5 (elev-07) |
| `loggstrategi-v5-elev-32-dmz.md` | Loggstrategi, version 5, DMZ-zonen (elev-32) |
| `loggstrategi-v5-elev-39-applikation….md` | Loggstrategi, version 5, applikationszonen (elev-39) |
| [`Teamöverenskommelse.md`](dokument/Teamöverenskommelse.md) | Teamets gemensamma regler och arbetssätt |
| `playbooks/` | Playbooks för hantering av händelser |
| `policy-elev-39/` | Policydokument |
| `workshop2-elev-39/` | Material från Workshop 2 |

### `filer/`: konfiguration

| Fil | Innehåll |
|---|---|
| `zon-alex-v.nft` | nftables-regelverk för zonen (tabell `inet zon`, `policy drop`) |
| `60-brandvagg.conf` | Brandväggsrelaterad konfigurationsfil **ligger under /etc/rsyslog.d/ och är konfigurationen för att loggarna skickas rätt och med TLS** |

### `rapporter/`: resultat och bevis

| Fil | Innehåll |
|---|---|
| [`hardningsrapport-elev-39.md`](rapporter/hardningsrapport-elev-39.md) | Rapport över genomförd härdning och hur den verifierades |
| [`korrelationstabellen.md`](rapporter/korrelationstabellen.md) | Tabell som kopplar händelser, loggar och larm |

### `test/`: kontroll

| Fil | Innehåll |
|---|---|
| `test-alex-v.sh` | Skript som kontrollerar att reglerna och tjänsterna beter sig som avsett **körs med hjälp av testfall.csv och testar utgående anslutningar** |

### `eMudhra/`: incidentstudie

| Fil | Innehåll |
|---|---|
| `eMudhra Intermediate CA Compromise` | Underlag om händelsen med komprometterad mellan-CA |
| [`eMudhra-alex.md`](eMudhra/eMudhra-alex.md) | Analys av händelsen |

### `AI-loggning/`: användning av AI

| Fil | Innehåll |
|---|---|
| `elev-32 logg` | AI-logg för elev-32 |
| `elev-45-logg` | AI-logg för elev-45 |
| [`metodbilaga-elev-39.md`](AI-loggning/metodbilaga-elev-39.md) | Metodbilaga: hur AI har använts och hur svaren har kontrollerats |

### `gamla dokument/`

Äldre versioner som sparas av historiska skäl. Använd dem inte som underlag. Den gällande versionen ligger i `dokument/`.

---

## Så håller vi repot ordnat

- Nya dokument läggs i rätt mapp enligt tabellerna ovan, och raden läggs till i den här filen.
- Ersätts ett dokument med en ny version flyttas den gamla till `gamla dokument/`.
- Varje konfigurationsfil i `filer/` ska ha en motsvarande rad i en rapport som visar att den har verifierats.
- Skriv aldrig lösenord, nycklar eller tokens i repot.

## Kontakt och ansvar

| Del | Ansvarig |
|---|---|
| Klientzonen | Mouhamad |
| DMZ | Alex O |
| Appzonen | Alexander S |
| Databaszonen | Alex V |

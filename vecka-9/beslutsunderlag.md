# Beslutsunderlag – Zonuppdraget

**Team:** Team Äpplena (Team 8) · Mouhamad (klientzon, elev-07), Alex O (DMZ, elev-32), Alexander (applikationszon, elev-39), Alex V (datazon, elev-45)
**Status:** Utkast 2 december 2026, ska granskas av teamet
**AI-stöd:** Utkastet är skrivet med AI-stöd (Claude) utifrån teamets filer i repot. Teamet har granskat och rättat det. Se metodbilagan.

Varje beslut nedan skrivs som en ADR (Architecture Decision Record): kontext, övervägda alternativ, valt alternativ, konsekvenser och status. Varje beslut slutar i en klassificerad tillgång, ett krav eller en fråga som ska kunna besvaras i efterhand.

Lagkrav enligt studieguiden för vecka 9 [kontrollera mot paragraftexten]:
- **Cybersäkerhetslagen (2025:1506):** 2 kap. 3 § om säkerhetsåtgärder och 2 kap. 5–8 §§ om rapportering
- **MCFFS 2026:11:** 3 kap. 11 § om informationsklassning, 4 kap. 11 § om segment och godkända informationsflöden, 4 kap. 21–23 §§ om loggning, analys och korrekt tid samt 4 kap. 25 § om kryptering av säkerhetsloggar

## Beslutslista

| # | Beslut | Övervägt alternativ | Avgörande skäl | Källa | Skyddar | Krav |
|---|---|---|---|---|---|---|
| 1 | Fyra zoner i 10.40.8.0/24 | Sex zoner i 10.40.0.0/16 | Sex zoner fick inte plats i teamnätet (påpekat av Peter) | vecka-2/tillgangsforteckning.md, vecka-4/adressplan-flodestabell-teamnat.md | Förutsättning för beslut 2–3 | MCFFS 4 kap. 11 § |
| 2 | DMZ och applikationszon som separata zoner | Gemensam serverzon (webb och app) plus hanteringszon | En zon per teammedlem och server; hanteringen finns redan i labbnätet | vecka-2/adressplan.md, vecka-4/… | Kunddatabasen (Hög) | MCFFS 4 kap. 11 § |
| 3 | Default deny i båda riktningarna, med loggade drop-regler | Filtrera bara inkommande trafik och lämna utgående öppen | En kapad server ska inte kunna ringa hem eller skicka ut data, och varje stopp ska synas | vecka-8/zon.nft, vecka-8/testprotokoll-elev-39/ | Kunddatabasen (Hög); frågan "vilken trafik blockerades?" | MCFFS 4 kap. 11 § och 21 § |
| 4 | Loggar till loggservern över TLS (tcp 6514) | Klartext-syslog på tcp 514 (användes vecka 4) | Loggar ska inte kunna läsas eller ändras på vägen | vecka-5/60-brandvagg.conf, vecka-4/… (D5) | Loggservern (Hög); kravet att visa vem som gjort vad | MCFFS 4 kap. 25 § |
| 5 | Urval av loggkällor med en fråga bakom varje källa | "Logga allt" | Varje källa ska besvara en fråga, annars blir det bara brus | vecka-5/loggstrategi-v5-*.md, vecka-5/loggkallekarta-alex-v.md | Frågorna "vem loggade in?" och "vad ändrades?" | MCFFS 4 kap. 21–22 §§ |
| 6 | Egna detektioner med uppmätt normalnivå | Bara Wazuhs standardregler, eller larm på varje misslyckad inloggning | Standardreglerna larmade inte på allt; larm på varje försök ger för mycket brus | vecka-6/ | Upptäckt av intrång (cybersäkerhetslagen, incidenthantering) | MCFFS 4 kap. 22 §; cybersäkerhetslagen 2 kap. 3 § |
| 7 | SELinux i enforcing med egen domän för tjänsten | Permissive-läge, eller att ta in audit2allow-förslag utan granskning | Tjänsten ska bara få göra det den behöver | vecka-7/ | Servrarna och tjänsten zonvakt | Cybersäkerhetslagen 2 kap. 3 § (åtkomstkontroll) |

## Besluten

### Beslut 1: Fyra zoner i stället för sex

**Kontext.** Den första zonmodellen hade sex zoner (klient, gäst, DMZ, applikation, data och hantering) i nätet 10.40.0.0/16 (vecka-2/tillgangsforteckning.md). Teamet fick sedan nätet 10.40.8.0/24 tilldelat, och Peter påpekade att sex zoner inte rymdes där.

**Övervägda alternativ.** Behålla sex zoner med mindre subnät, eller gå ner till fyra.

**Valt alternativ.** Fyra zoner: klientzon 10.40.8.0/27, DMZ 10.40.8.32/27, applikationszon 10.40.8.64/28 och datazon 10.40.8.80/28.

**Konsekvenser.** Gästzonen försvann, eftersom gäster inte ingår i labbet. Hanterings- och loggzonen behövdes inte, eftersom jump-server och loggserver redan ligger i labbnätet 172.20.1.0/24. Varje zon har plats för de servrar den behöver.

**Status.** Genomfört.

### Beslut 2: DMZ och applikationszon i stället för en gemensam serverzon

**Kontext.** En mellanversion (vecka-2/adressplan.md) hade fyra zoner: klient, server (webb och app tillsammans), data och hantering. Teamet är fyra personer med en server var, och hanteringen finns redan i labbnätet.

**Övervägda alternativ.** Klient, server, data och hantering, eller klient, DMZ, applikation och data.

**Valt alternativ.** Klient, DMZ, applikation och data.

**Avgörande skäl.** En zon per teammedlem och server. Hanteringszonen hade blivit tom.

**Konsekvenser.** Webbserver och applikationsserver hamnar i varsin zon. En kapad webbserver når bara applikationen på tcp 8080 (F2) och aldrig databasen. Databasen nås bara från applikationszonen på tcp 5432 (F3). Det skyddar kunddatabasen, som är klassad Hög eftersom den innehåller personuppgifter (vecka-3/klassificering-och-zoner.md).

**Status.** Genomfört och testat.

### Beslut 3: Default deny i båda riktningarna, med loggade drop-regler

**Kontext.** När vi kom in var nätet platt, och alla servrar nådde varandra.

**Övervägda alternativ.** Att bara filtrera inkommande trafik och lämna utgående öppen, vilket är ett vanligt standardläge. Eller att neka även utgående trafik.

**Valt alternativ.** Både `in` och `ut` har `policy drop` (vecka-8/zon.nft). Bara flödena i flödestabellen (F1–F3) och driftflödena (D1–D6) är öppna. Regeln för ett flöde skrivs på den mottagande zonens server. Varje nekat paket loggas med prefixet `ZON-IN-DROP` eller `ZON-UT-DROP`.

**Avgörande skäl.** Om utgående trafik är öppen kan en kapad server ringa hem eller skicka ut data. Loggprefixet gör att det går att visa att det är regelverket som stoppar, och det besvarar frågan "vilken trafik blockerades?" (vecka-5/loggstrategi-v5-elev-07.md).

**Konsekvenser.** Paketuppdateringar över HTTP/HTTPS (D7) är stängda och måste öppnas tillfälligt vid uppdatering [kontrollera: stämmer det för alla fyra servrar?]. Loggningen av drop-regler är begränsad till 10 rader per minut, så vid en flod syns inte varje paket.

**Status.** Genomfört och testat. Testprotokollet visar att T1 och T3 stoppas och att `ZON-UT-DROP` loggas (vecka-8/testprotokoll-elev-39/).

### Beslut 4: Loggar över TLS på tcp 6514

**Kontext.** Kunden måste i efterhand kunna visa vem som gjort vad. I vecka 4 skickades loggarna i klartext på tcp 514.

**Övervägda alternativ.** Fortsätta med klartext på 514, eller byta till TLS på 6514.

**Valt alternativ.** TLS på 6514, där loggserverns certifikat kontrolleras mot namnet `log.sec.chas-lab.dev`. Sändningen köas och sparas vid avstängning, och nya försök görs tills loggservern svarar (vecka-5/60-brandvagg.conf).

**Avgörande skäl.** MCFFS 2026:11 4 kap. 25 § kräver att säkerhetsloggar krypteras vid överföring. Loggservern är klassad Hög.

**Konsekvenser.** Loggarna kan inte läsas eller ändras på vägen, och de finns kvar centralt även om en server kapas. Loggar tappas inte vid ett kort avbrott, men en lång driftstörning kan fylla disken på servern. Certifikatet måste hållas giltigt.

**Status.** Genomfört. Verifierat den 1 december: en händelse på elev-45 kom fram till loggservern över TLS och syntes i Wazuh inom ca 1,5 sekunder.

### Beslut 5: Urval av loggkällor, med en fråga bakom varje källa

**Kontext.** Varje server har många loggkällor, men "vi loggar allt" är ingen loggstrategi.

**Övervägda alternativ.** Skicka allt, eller välja de källor som behövs för att besvara bestämda frågor.

**Valt alternativ.** Varje loggstrategi har fem frågor, och bara de källor som behövs för att besvara dem tas med. Källor som ingen fråga behöver, till exempel maillog och spooler, stryks med ett skäl (vecka-5/).

**Konsekvenser.** Mindre brus i Wazuh. En fråga som ingen har formulerat kan inte besvaras i efterhand.

**Status.** Genomfört för alla fyra servrar.

### Beslut 6: Egna detektioner med uppmätt normalnivå

**Kontext.** Wazuhs standardregler larmade inte på allt teamet behövde upptäcka, till exempel beaconing.

**Övervägda alternativ.** Bara standardreglerna, larm på varje enskilt misslyckat försök (regel 5710), eller egna monitorer med en tröskel och en uppmätt normalnivå [kontrollera: övervägde ni 5710 på riktigt?].

**Valt alternativ.** Fyra detektioner med varsin playbook: SSH brute force, där regel 5712 slår till efter åtta misslyckade försök från samma källa och normalnivån är 1 träff på 31 minuter på elev-32; root-kommando via auditd; beaconing; och zonöverträdelse med SELinux (vecka-6/, vecka-7/).

**Konsekvenser.** Larmen går att läsa och agera på. Långsamma försök under tröskeln missas, och normalnivån är mätt i labbet och inte i kundens drift.

**Status.** Genomfört. Playbookarna är inte korstestade av någon annan i teamet [kontrollera].

### Beslut 7: SELinux i enforcing med egen domän

**Kontext.** Tjänsten zonvakt körs på servrarna och ska bara få göra det den behöver.

**Övervägda alternativ.** Permissive-läge, som bara loggar och inte stoppar, eller att ta in förslag från `audit2allow` utan granskning.

**Valt alternativ.** Enforcing, med en egen domän `zonvakt_t` och en egen policymodul. Förslag från `audit2allow` granskas innan de tas in.

**Konsekvenser.** Om tjänsten kapas kan den inte skriva utanför det policyn tillåter. Nya behov kräver en policyändring.

**Status.** Genomfört och verifierat på elev-39 och elev-32 (vecka-7/). [kontrollera: elev-07 och elev-45]

## Ändring som kommer ur incidentrapporten

Korrelationstabellen för incidenten den 18 november (vecka-8/korrelationstabellen.md) visade att elev-45 skickade loggar till fel port (1514) på loggservern. Därför fanns bara den lyckade inloggningen centralt. Skanning, brute force och exfiltrering syntes inte i Wazuh, och ingen detektion larmade.

**Ändring:** loggkedjan på elev-45 rättades så att loggarna går till tcp 6514 över TLS, som på övriga servrar [kontrollera: vad ändrades exakt?]. Ändringen verifierades den 1 december, då ett inloggningsförsök på elev-45 syntes på loggservern och i Wazuh.

**Lärdom:** loggkedjan ska verifieras från varje server efter varje ändring, inte bara antas fungera.

## Kvarstående risker och var Zero Trust inte tillämpas

NIST SP 800-207 säger att tillit inte ska följa av nätverksplats. Lösningen gör inte det fullt ut (vecka-2/markeringstabell.md):

- **Källadressen räcker som bevis.** SSH från jump (D1) litar på källadressen, utan MFA. Databasen litar på att anropet kommer från applikationszonens adresser. Loggservern tar emot allt på 6514 utan klientcertifikat.
- **Loggserver och Wazuh är en enda felpunkt.**
- **Brute force under tröskeln** och från många källor upptäcks inte.
- **Normalnivån** är mätt i labbet och inte i kundens drift.

Förslag på nästa steg: SSH med bara nycklar och MFA, mTLS mellan webb och app, klientcertifikat mot loggservern, och redundant loggning.

## Koppling till rapporteringskraven

Enligt cybersäkerhetslagen 2 kap. 5–8 §§ ska en betydande incident rapporteras till NCSC (CSIRT-enheten vid FRA): tidig varning inom 24 timmar, incidentanmälan inom 72 timmar och slutrapport inom en månad efter incidentanmälan. Central loggning och detektionerna gör att en händelse syns inom sekunder, vilket ger tid att bedöma den inom fristen. Det förutsätter att loggkedjan fungerar, vilket är skälet till lärdomen ovan.

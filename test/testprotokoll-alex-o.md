# Testprotokoll – DMZ-server elev-32 (10.40.8.33 / 172.20.1.132)

**Datum:** 2026-12-03
**Utfört av:** Alex O (elev-32)
**Regelverk:** `/etc/nftables/zon.nft` (kopia i `vecka-8/zon-alex-o.nft`)
**Syfte:** Visa att regelverket släpper igenom F1, F2 och D1 enligt flödestabellen och stoppar trafik som inte står där (kursmål 6).

## Upplägg

- Förväntat utfall skrevs innan testerna kördes.
- Inkommande trafik testas från andra maskiner. De tidigare testerna gick från servern till sig själv via `lo`, som accepteras före alla regler, och visade därför inget om regelverket.
- Policy är `drop` i båda riktningarna. Stoppad trafik ger timeout, inte "connection refused".
- Stoppad trafik loggas med prefix `ZON-IN-DROP` / `ZON-UT-DROP`. Loggraderna visar att det var brandväggen som stoppade.
- Ingen tjänst lyssnar på 443. Under T1 används en tillfällig lyssnare (`sudo ncat -lk 443`), så att ett accepterat paket ger "Connected".
- Jump (172.20.1.2) når inte nätet 10.40.8.0. SSH mot 10.40.8.33 gav timeout utan loggrad, alltså kom paketet aldrig fram. D1 testas därför mot DMZ-serverns adress på jump-nätet, 172.20.1.132.

## Testfall

| Id | Flöde | Från | Till | Kommando | Förväntat utfall | Faktiskt utfall | OK |
|----|-------|------|------|----------|------------------|-----------------|----|
| T1 | F1 | Klientservern (10.40.8.0/27) | 10.40.8.33:443 | `nc -zv -w3 10.40.8.33 443` | Ansluter. Regel F1 (10.40.8.0/27 → 443) släpper in. | Ej utfört: inloggning på klientservern återstår. | – |
| T2 | F1 negativ | Jump 172.20.1.2 (utanför klientzonen) | 172.20.1.132:443 | `timeout 3 bash -c 'echo > /dev/tcp/172.20.1.132/443'` | Timeout. Ingen regel matchar, policy drop. Loggrad ZON-IN-DROP SRC=172.20.1.2 DPT=443. | Kod 124 (timeout). Loggrad ZON-IN-DROP SRC=172.20.1.2 DPT=443 finns. | ✅ |
| T3 | D1 | Jump 172.20.1.2 | 172.20.1.132:22 | `ssh -o ConnectTimeout=5 student@172.20.1.132 hostname` | Inloggning lyckas. Regel D1 släpper in. | Inloggning lyckades, svar `elev-32`. | ✅ |
| T4 | F2 | DMZ 10.40.8.33 | Appservern (10.40.8.64/28):8080 | `nc -zv -w3 <app-ip> 8080` | Ansluter. Regel F2 i kedjan ut släpper ut. | Ej utfört: appserverns adress inte bekräftad. | – |
| T5 | F2 negativ | DMZ 10.40.8.33 | Appservern (10.40.8.64/28):22 | `nc -zv -w3 <app-ip> 22` | Timeout. Ingen regel i kedjan ut, policy drop. Loggrad ZON-UT-DROP DPT=22. | Ej utfört (se T4). | – |

## Loggrader (bevis)

T2, stoppad HTTPS från jump:

    Dec 03 10:26:02 elev-32 kernel: ZON-IN-DROP IN=eth1 SRC=172.20.1.2 DST=172.20.1.132 PROTO=TCP SPT=44966 DPT=443 SYN
    Dec 03 10:26:03 elev-32 kernel: ZON-IN-DROP IN=eth1 SRC=172.20.1.2 DST=172.20.1.132 PROTO=TCP SPT=44966 DPT=443 SYN

Extra: okänd trafik från internet stoppas och loggas med takt:

    Dec 03 10:03:46 elev-32 kernel: ZON-IN-DROP IN=eth0 SRC=91.92.40.12 DST=2.28.32.44 PROTO=TCP DPT=80 SYN
    Dec 03 10:10:16 elev-32 kernel: ZON-IN-DROP IN=eth0 SRC=165.154.36.218 DST=2.28.32.44 PROTO=TCP DPT=80 SYN
    Dec 03 10:13:04 elev-32 kernel: ZON-IN-DROP IN=eth0 SRC=35.210.130.159 DST=2.28.32.44 PROTO=TCP DPT=80 SYN
    Dec 03 10:15:57 elev-32 kernel: ZON-IN-DROP IN=eth0 SRC=149.20.190.199 DST=2.28.32.44 PROTO=TCP DPT=80 SYN

## Övriga kontroller efter ändringar

| Kontroll | Resultat |
|----------|----------|
| `nft -c -f /etc/nftables/zon.nft` | Inga fel |
| `dnf makecache` efter att D7 tagits bort | Fungerar, bara via D9 (Rockys spegel 146.75.122.132) |
| `chronyc -n sources` | Synkar mot 213.239.239.164, den enda adress D4 tillåter |
| `60-brandvagg.conf` borttagen, `rsyslogd -N1` | Inga fel. Loggar går bara via TLS (6514) enligt `50-central.conf` |
| CTF-regler F3, F4, F5 (SSH från 172.20.1.203) | Borttagna, finns inte i `nft list ruleset` |
| `ct state invalid drop` i kedjan ut | Finns, första regeln |

## Slutsats

T2 och T3 gav förväntat utfall: HTTPS från en adress utanför klientzonen stoppas tyst och loggas, och SSH från jump släpps in enligt D1. T1, T4 och T5 är inte körda än och kompletteras när klientserverns och appserverns adresser är bekräftade.
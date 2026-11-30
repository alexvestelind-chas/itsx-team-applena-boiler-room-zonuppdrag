tid: UTC
fångst: elev-45

| Steg | Nätverksbevis | Loggbevis | Larmade en detektion? | Lucka |
|---|---|---|---|---|
| 1. Central loggning | var 5e sekund så skickas det ett paket till loggservern på fel port (1514) som får en RST tillbaka | finns ej centralt | nej | ja |
| 2. Skanning (T1046) | paket 89-533 ~11:18:19 till 11:18:31  | finns ej centralt | nej | ja |
| 3. Bruteforce (T1110) | paket 537-688 ~11:18:34 till 11:18:38 | finns ej centralt | nej | ja |
| 4. Lyckad inloggning (T1078) | paket 689-736 | 2026-11-18T11:18:41.891176+00:00 elev-45 sshd[11358]: Accepted password for student from 172.20.1.109 port 56200 ssh2 nonce=9b4dfa3a` | ja | nej |
| 5. Exfiltreringen (T1048) | paket 700-732 ~11:18:48 till 11:18:54 | finns ej centralt | nej | ja |

sökningarna
predecoder.timestamp >= "2026-11-18T11:15:00Z" and predecoder.timestamp <= "2026-11-18T11:20:00Z" and location: *elev-45* gav bara 1 loggpost i wazuh (den lyckade ssh-inloggningen).
Kunde inte hitta andra loggposter även när jag testade filtrera på location: *scenario* and not full_log: *sshd*.
Den lyckade inloggningen ligger i wazuh-alerts-* också med rule.id: 5715

Loggstrategin som borde ändras är svår att veta eftersom loggarna inte kommer fram alls. Det första som borde ändras är att loggarna ska skicka till loggservern på rätt port, sen skulle man kolla på vad det är för loggar som skickas.

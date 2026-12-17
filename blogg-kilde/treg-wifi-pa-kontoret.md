---
tittel: "Treg Wi-Fi på kontoret? Slik finner du døde soner og flaskehalser"
publisert: "2026-12-17"
metabeskrivelse: "Treg eller ustabil Wi-Fi på kontoret? Slik finner du ut om problemet er linjen eller det trådløse nettet, hvordan du kartlegger dekningen og hva som hjelper."
målsøk:
  - "treg wifi kontor"
  - "kartlegge wifi dekning"
foreslått_url: "cloud247.no/blogg/treg-wifi-pa-kontoret"
---

# Treg Wi-Fi på kontoret? Slik finner du døde soner og flaskehalser

«Nettet er tregt.» Det er en av de vanligste klagene en IT-ansvarlig får, og en av de vanskeligste å feilsøke. Er det internettlinjen, ruteren, det trådløse nettet eller bare møterommet i enden av gangen? Svaret avgjør om løsningen er en raskere linje, et ekstra aksesspunkt eller å flytte ett som allerede står der.

Her er en fremgangsmåte som skiller de vanligste årsakene fra hverandre.

## Først: er det linjen eller Wi-Fi-en?

Det første steget er å finne ut hvor problemet sitter.

1. **Mål med kabel.** Koble en PC med nettverkskabel direkte til ruteren eller en svitsj og kjør en hastighetstest. Det viser hva linjen faktisk leverer.
2. **Mål trådløst rett ved aksesspunktet.** Stå i samme rom som aksesspunktet og kjør den samme testen.
3. **Mål der folk klager.** Gå til møterommet, kontorlandskapet eller hjørnet der det er tregt, og test igjen.

Sammenlign resultatene:

| Resultat | Sannsynlig årsak |
|---|---|
| Tregt også med kabel | Linjen, brannmuren eller ruteren. Kontakt leverandøren eller sjekk utstyret. |
| Raskt med kabel, tregt trådløst rett ved aksesspunktet | Aksesspunktet, kanalvalg eller forstyrrelser. |
| Raskt nær aksesspunktet, tregt lenger unna | Dekning. Det trengs flere eller bedre plasserte aksesspunkter. |
| Varierer gjennom dagen | Kapasitet. For mange enheter på samme aksesspunkt i perioder. |

Se ikke bare på hastigheten. **Ping** (svartid) og **jitter** (hvor mye svartiden varierer) avgjør hvordan Teams-møter og videosamtaler oppleves. En linje kan ha god hastighet og likevel gi hakkete lyd hvis jitteren er høy.

## Kartlegg dekningen rom for rom

Det mest nyttige du kan gjøre, er å gå rundt i lokalene og måle signalstyrken der folk faktisk sitter. Signalstyrken oppgis i dBm, og tallene er negative: jo nærmere null, desto bedre.

| Signalstyrke | Hva det betyr |
|---|---|
| Bedre enn −67 dBm | Godt nok for videomøter og samtaler. |
| −67 til −75 dBm | Fungerer for vanlig bruk, men kan svikte i videomøter. |
| Svakere enn −75 dBm | Ustabilt. Her vil folk merke problemer. |

Noter resultatene på en plantegning. Da ser du raskt mønsteret: døde soner bak betongvegger, i trapperom og i hjørner langt fra nærmeste aksesspunkt.

## De vanligste årsakene

### Vegger, glass og avstand

Betong, murvegger, heisjakter og glass med metallbelegg demper signalet kraftig. Et aksesspunkt som står i et skap, bak en skjerm eller på gulvet, gir også dårligere dekning enn ett som henger i taket midt i rommet.

### 2,4 GHz mot 5 GHz og 6 GHz

- **2,4 GHz** når lenger og går bedre gjennom vegger, men har få kanaler, mye forstyrrelser og lavere hastighet.
- **5 GHz** har flere kanaler og høyere hastighet, men kortere rekkevidde.
- **6 GHz** (Wi-Fi 6E og Wi-Fi 7) har mye ledig kapasitet, men enda kortere rekkevidde, og krever at både aksesspunkt og enhet støtter det.

På et kontor bør de fleste enheter bruke 5 GHz eller 6 GHz. 2,4 GHz er best egnet for enheter som trenger rekkevidde mer enn hastighet.

### Kanaler som overlapper

I 2,4 GHz-båndet overlapper kanalene hverandre. Står flere aksesspunkter, dine egne eller naboens, på kanaler som overlapper, forstyrrer de hverandre. Det vanlige rådet er å bruke kanal 1, 6 og 11. I 5 GHz er det flere kanaler å velge mellom, men brede kanaler (80 eller 160 MHz) kan også krasje med naboer i tette kontorbygg.

### For mange enheter på samme aksesspunkt

Et aksesspunkt deler kapasiteten mellom alle som er koblet til. Et møterom med 20 bærbare PC-er, telefoner og en skjermdeling kan bli tregt selv om signalet er sterkt. Da hjelper det med flere aksesspunkter med lavere sendestyrke, ikke ett kraftigere.

### Gammelt utstyr

En enkelt eldre enhet kan senke farten for alle på samme aksesspunkt. Det samme gjelder aksesspunkter og rutere som ikke har fått programvareoppdateringer på flere år.

## Hva hjelper?

1. **Flytt før du kjøper.** Et aksesspunkt i taket, midt i området det skal dekke, gjør ofte mer enn et nytt og dyrere.
2. **Legg til aksesspunkter der målingene viser døde soner,** og koble dem med kabel der det er mulig. Mesh uten kabel fungerer, men halverer ofte kapasiteten for hvert ledd.
3. **Bruk samme nettverksnavn (SSID)** på alle aksesspunktene, slik at enhetene kan bytte sømløst når folk flytter seg.
4. **Slå på 5 GHz og 6 GHz** og la enhetene foretrekke dem.
5. **Oppdater programvaren** på ruter og aksesspunkter.
6. **Mål på nytt** etter hver endring, så du ser hva som faktisk hjalp.

## Vanlige spørsmål

**Hvor rask internettlinje trenger et lite kontor?**
Det kommer an på hva dere gjør. Videomøter bruker typisk noen få Mbit/s per deltaker i hver retning. For de fleste små kontorer er stabilitet, lav ping og lav jitter viktigere enn maksimal hastighet.

**Hjelper en Wi-Fi-forsterker?**
Noen ganger, men en forsterker uten kabel tar ofte halve kapasiteten. Et ekstra aksesspunkt koblet med kabel er nesten alltid bedre.

**Hvorfor viser hastighetstesten noe annet enn det vi betaler for?**
Hastigheten du betaler for, gjelder linjen inn til bygget. Trådløst vil du nesten alltid få mindre, og resultatet avhenger av avstand, vegger og hvor mange som bruker nettet samtidig.

**Hvor ofte bør vi måle?**
Når noe endres: nye lokaler, ommøblering, flere ansatte eller nytt utstyr. Og når folk begynner å klage.

## Kort oppsummert

- Mål først med kabel, så trådløst nær aksesspunktet og der folk klager. Da ser du om det er linjen eller Wi-Fi-en.
- Se på ping og jitter, ikke bare hastighet, særlig hvis videomøtene hakker.
- Kartlegg signalstyrken rom for rom. Svakere enn −75 dBm gir problemer.
- Flytt aksesspunkter før du kjøper nye, og koble nye med kabel der det går.

**Vil du se hvordan nettet ditt faktisk presterer?** Med Speedtest kan du måle hastigheten på internettforbindelsen og kartlegge Wi-Fi-dekningen i lokalene: nedlasting, opplasting, ping og jitter, og hvor signalet er svakt. [Prøv Speedtest](https://speedtest.cloud247.no/?utm_source=blogg&utm_medium=blog&utm_campaign=des-blogg&utm_content=wifi-cta-bunn).

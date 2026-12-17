---
tittel: "Hvilke sårbarheter bør du patche først? CVE, CVSS og KEV forklart"
publisert: "2026-12-17"
metabeskrivelse: "Hver måned kommer det hundrevis av nye sårbarheter. Slik bruker du CVSS, EPSS og KEV-listen til å finne ut hva som må patches først."
målsøk:
  - "prioritere sårbarheter"
  - "hva er CVE CVSS KEV"
foreslått_url: "cloud247.no/blogg/hvilke-sarbarheter-bor-du-patche-forst"
---

# Hvilke sårbarheter bør du patche først? CVE, CVSS og KEV forklart

Patch Tuesday kommer den andre tirsdagen hver måned, med titalls rettelser bare fra Microsoft. I tillegg kommer oppdateringer for nettlesere, brannmurer, VPN-løsninger og alt annet dere bruker. Ingen IT-avdeling rekker å gjøre alt på én dag, og det er heller ikke nødvendig. Spørsmålet er hva som må gjøres i dag, og hva som kan vente til neste vedlikeholdsvindu.

Her er begrepene du trenger, og en enkel måte å prioritere på.

## CVE: navnet på sårbarheten

En **CVE** (Common Vulnerabilities and Exposures) er et unikt nummer for en kjent sårbarhet, for eksempel `CVE-2026-12345`. Nummeret sier ingenting om hvor alvorlig sårbarheten er, bare at den er registrert og kan omtales entydig. Det er CVE-nummeret leverandører, sikkerhetsvarsler og skannere bruker for å snakke om det samme.

## CVSS: hvor alvorlig er den i teorien?

**CVSS** (Common Vulnerability Scoring System) gir hver sårbarhet en score fra 0 til 10:

| CVSS-score | Alvorlighet |
|---|---|
| 0,1–3,9 | Lav |
| 4,0–6,9 | Middels |
| 7,0–8,9 | Høy |
| 9,0–10,0 | Kritisk |

Scoren tar hensyn til ting som om sårbarheten kan utnyttes over nettverket, om angriperen må være innlogget, og hva som kan skje: lekkasje av data, endring av data eller at systemet stopper.

Svakheten er at CVSS beskriver det teoretisk verste tilfellet. En stor andel av alle sårbarheter får høy eller kritisk score, men bare en liten del av dem blir faktisk utnyttet. Sorterer du bare på CVSS, får du en lang liste der alt haster, og da haster i praksis ingenting.

## KEV: blir den utnyttet nå?

**KEV** (Known Exploited Vulnerabilities) er en liste som vedlikeholdes av den amerikanske sikkerhetsmyndigheten CISA. Den inneholder sårbarheter som det finnes bevis for at angripere **faktisk utnytter**. Amerikanske føderale etater er pålagt å rette dem innen fastsatte frister, men listen er nyttig for alle.

Står en sårbarhet på KEV-listen, er det ikke lenger et teoretisk spørsmål. Noen bruker den allerede, og den bør gå foran nesten alt annet.

## EPSS: hvor sannsynlig er det at den blir utnyttet?

**EPSS** (Exploit Prediction Scoring System) fra FIRST anslår sannsynligheten for at en sårbarhet blir utnyttet de neste 30 dagene. Der CVSS svarer på «hvor ille kan det bli?», svarer EPSS på «hvor sannsynlig er det?». En sårbarhet med høy CVSS og lav EPSS kan ofte vente litt. En med middels CVSS og høy EPSS bør du se på raskt.

## En enkel prioriteringsrekkefølge

1. **Står på KEV-listen og finnes hos dere:** Patch nå. Dette er det angripere bruker i dag.
2. **Systemer som er eksponert mot internett:** VPN, brannmurer, e-postservere, eksterne webtjenester og fjerntilgang. Høy CVSS her bør tas raskt, fordi hvem som helst kan nå dem.
3. **Høy EPSS eller offentlig tilgjengelig utnyttelseskode:** Prioriter selv om sårbarheten ikke står på KEV ennå.
4. **Kritisk og høy CVSS på interne systemer:** Ta det i neste faste vedlikeholdsvindu.
5. **Resten:** Følg den vanlige oppdateringsrutinen.

Det viktigste spørsmålet er alltid om dere faktisk har det sårbare produktet og versjonen. En kritisk sårbarhet i noe dere ikke bruker, er ikke deres problem. Da trenger du oversikt over hva som kjører hvor.

## Gjør det til en rutine

- **Ha oversikt over det dere har:** operativsystemer, programvare, nettverksutstyr og skytjenester. Uten den vet du ikke hva som er relevant.
- **Les sammendragene etter Patch Tuesday** og sjekk om noe er markert som utnyttet.
- **Følg med på KEV-listen** og leverandørenes sikkerhetsvarsler, særlig for utstyr mot internett.
- **Automatiser det som kan automatiseres.** I Microsoft 365 kan Windows Update for Business og Intune rulle ut oppdateringer i ringer, slik at en liten testgruppe får dem først.
- **Ha en plan for unntak.** Kan noe ikke patches med en gang, begrens tilgangen til det eller slå av funksjonen som er sårbar til rettelsen er på plass.

## Vanlige spørsmål

**Bør vi alltid patche alt med CVSS 9 eller høyere med en gang?**
Ikke nødvendigvis. Det avhenger av om dere har produktet, om det er eksponert og om sårbarheten faktisk blir utnyttet. KEV og EPSS hjelper deg å skille ut det som haster.

**Hva er en nulldagssårbarhet?**
En sårbarhet som blir utnyttet før leverandøren har en rettelse klar. Da må du ofte bruke midlertidige tiltak, som å blokkere tilgang eller slå av en funksjon, til oppdateringen kommer.

**Hvor ofte oppdateres KEV-listen?**
Flere ganger i uken. Derfor lønner det seg å følge den fortløpende, ikke bare én gang i måneden.

**Trenger et lite firma egentlig dette?**
Ja, men i mindre skala. Mange angrep mot små bedrifter bruker kjente sårbarheter i VPN, brannmurer og e-postsystemer som ikke er oppdatert. Å holde disse oppdatert gir mye beskyttelse for lite innsats.

## Kort oppsummert

- CVE er navnet, CVSS er hvor alvorlig sårbarheten kan være, EPSS er hvor sannsynlig det er at den blir utnyttet, og KEV viser hva som faktisk blir utnyttet.
- Patch først det som står på KEV-listen, og det som er eksponert mot internett.
- Sjekk alltid om dere faktisk har det sårbare produktet før du lar det styre prioriteringen.
- Gjør det til en rutine, ikke en brannøvelse.

**Vil du se hva som haster akkurat nå?** Security Central samler CVE-data, kjente utnyttede sårbarheter og sikkerhetsnyheter i én oversikt. Du ser de viktigste funnene først, kan filtrere på plattform og periode, og finner raskt ut hva som bør prioriteres. [Åpne Security Central](https://securitycentral.cloud247.no/?utm_source=blogg&utm_medium=blog&utm_campaign=des-blogg&utm_content=sarbarheter-cta-bunn).

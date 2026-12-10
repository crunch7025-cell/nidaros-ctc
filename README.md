# Nidaros CTC

Gruppemåler for benchrest: måler gruppestørrelsen **senter-til-senter (CTC)** ut fra skann eller foto av skiven, i mm og MOA. Laget for NBSK-stevner på Jonsvatnet.

**Prøv den:** https://crunch7025-cell.github.io/nidaros-ctc/
**Manual (norsk, utkast):** https://crunch7025-cell.github.io/nidaros-ctc/manual.html

> Under testing. Programmet er et hjelpemiddel. Kampledelsen og dommerne har siste ord om offisielle resultater.

## Hva den gjør

- Åpner skann (TIFF, JPG, PNG, PDF) og foto (også HEIC), og finner ramme, merkelapp og skala selv der det er mulig.
- Regner CTC etter NBSF-reglene: ytterkant–ytterkant minus kaliber (6,17 mm), med 1 MOA straff per skudd utenfor ramma.
- Sjekker skalaen mot flere uavhengige kilder (skannerens oppløsning, ramma, firkanten, ringene og egne målinger) og viser grønn, gul eller rød kontroll.
- Viser i en egen boks hvordan tallet ble til: metode, skala, hullplassering, oppløsning og straff.
- Valgfri «magnet» som hjelper med å sette markøren midt i hullet. Den sier fra når den er usikker.
- Tabell over målte grupper med nedlasting til CSV, inkludert beskrivelse av hvordan hver måling ble gjort.

Alt kjører i nettleseren din. Bildene sendes ikke til noen server.

## Slik kommer du i gang

1. Åpne siden og velg skivetype og avstand under «Oppsett».
2. Velg bildet av skiven. Programmet prøver å sette ramme og skala selv.
3. Sjekk kalibreringsboksen. Grønn er det du vil ha.
4. Dra et søkeområde rundt gruppa og trykk «Finn ytterhull», eller sett hullene for hånd. Kontroller markørene.
5. Les resultatet, gi gruppa et navn og legg den i tabellen.

Best resultat får du med skann på 600 dpi. Se manualen for råd om foto og om hull i den svarte firkanten.

## Hjelp oss å teste

Send gjerne tilbakemelding med skjermbilde av boksene «Kalibrering» og «Måling», og oppgi hva dommeren målte. Det gjør det mulig å se hvor tallet avviker og hvorfor.

Kjente begrensninger står i manualen (kapittel 8). Blant annet er magneten eksperimentell og upålitelig på revne hull og hull i den svarte firkanten.

## Lisens og opphav

© 2026 Christian Lauvrud og Krister Bertilsson.
Lisens: [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Gratis for privat bruk og for ideelle foreninger. Se `LICENSE.txt`.

Programmet laster Tesseract.js (Apache-2.0, lesing av merkelapp) og heic2any (MIT, HEIC-bilder) fra internett ved behov.

---

## English summary

**Nidaros CTC** measures benchrest group size centre-to-centre (outer edge to outer edge minus bullet diameter, 6.17 mm) from a scan or photo of the target, in mm and MOA, including the 1 MOA penalty per shot outside the frame. It checks the image scale against several independent sources and shows a green/yellow/red check and a short technical description of how each number was obtained. Everything runs in your browser; images are not uploaded. The program is under testing and is an aid only. Official results remain with the match officials. The user interface can be switched to English; the manual is currently in Norwegian only.

Try it: https://crunch7025-cell.github.io/nidaros-ctc/

![Dokumentdeling-oversikt](https://github.com/user-attachments/assets/7a0777d4-caf4-4ef1-9f3c-04a1891dee58)


Tjenesten består av komponentene:

1. **Oslo Dokumentregister** - Informasjon om tilgjengelige dokumenter. XDS database.
2. **Oslo Dokumentlager** - Henting, oppbevaring og tilgjengeliggjøring av dokumenter. S3.
3. **Oslo Koblingspunkt** - Mottar henvendelser om dokumenter fra det nasjonale koblingspunktet hos Norsk Helsenett (NHN). XDS API.

_Vi har også laget en intern komponent som gjør det mulig å ta i bruk Dokumentdeling for elektroniske pasientjournaler (EPJ) som ikke har implementert støtte for dette enda. 4. **Dokumentmottak** - mottar dokumenter fra EPJ eller EPJ-spesifikke adaptere. XDS receiver._

## Formål
Tjenesten vil gjøre det mulig for innbyggere og helsepersonell å se tilgjengelige dokumenter fra helsetjenester i Oslo kommune.

### Hvordan vi går frem
Først vil noen få innbyggere få tilgang til sine epikriser fra Oslo legevakt via Helsenorge.
Deretter vil tjenesten utvides til alle innbyggere som har tilgjengelige epikriser fra Oslo legevakt og Kommunal Akutt Døgnenhet.
Etterhvert vil også helsepersonell få tilgang til tilgjengelige epikriser via kjernejournal.
På sikt skal det kobles på flere kilder, og bli mulig å dele flere dokumenttyper enn epikriser. Detaljene om videre utvidelse av tjenesten er ikke bestemt enda.

## Bruk
### Kilder
CGM Vision - Elektronisk pasientjournal i bruk på Oslo legevakt og Kommunal Akutt Døgnenhet (KAD).

### Tilgjengeliggjøring av journaldokumenter
Leger ved Oslo kommunale legevakt og Kommunal Akutt Døgnenhet (KAD) får mulighet til å tilgjengeliggjøre epikriser via CGM Vision.
Legen vil selv gjøre en vurdering av om det er forsvarlig og nyttig at epikrisen er tilgjengelig for pasient og/eller annet helsepersonell, og velger dette i EPJ.
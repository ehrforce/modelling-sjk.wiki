# Sammendrag av bildediagnostikk 
Målsetningen med modellene for bildediagnostikk er å definere et sammendrag av bildediagnostikk/-undersøkelser som er gjort. Dette gjøres for å samle inn informasjon til bl.a. sekundærdata for hvilken bildeundersøkelse som er gjort og hvor på kroppen. I tillegg ønskes et kortfattet resyme av resultatet på den enkelte modalitet. Klinikere har sagt at det holder med dato for da den første undersøkelsen/modaliteten ble gjort. Datofeltet er mest for å kunne finne tilbake til den opprinnelige radiologibeskrivelsen, for eksempel for å kontrollere/lete etter svaret det er gjort en "avskrift" av til sammendraget.

Merk at den opprinnelige radiologibeskrivelsen lagres et annet sted i pasientens journal. Det vil si i RIS/PACS eller i svarmodulen til EPJ (DIPS). 

## Modellering 
Første nivå i arbeidsflyten er å avklare hvorvidt det foreligger bildediagnostikk overhodet. Kartleggingsarketypen for diagnostiske undersøkelser, `openEHR-EHR-OBSERVATION.investigation_screening.v1` brukes for denne strukturen. 

- Kartleggingsformålet er definert med koden: `no.onk.kartlegging::02|Bildediagnostikk|`. 
- Brukeren svarer i skjermbildet på spørsmålet *Er bildediagnostiske undersøkelser gjennomført?* med svaralternativ Ja, Nei eller Ukjent. 

Dersom det er gjort bildediagnostikk er det av interesse hvilke modaliteter som er utført. Modalitet definers med følgende koder fra kodelisten `DICOM_modality`: 

| Kode | Navn            |
|------|-----------------|
| RG   | Røntgen         |
| MG   | Mammografi      |
| US   | Ultralyd        |
| CT   | CT              |
| MR   | MR              |
| NM   | Nukleærmedisin  |
| PT   | PET             |
| PTCT | PET-CT          |
| PTMR | PET-MR          |
| OT   | Annen modalitet |


Hver modalitet som kartlegges defineres i en instans av det innebygde CLUSTER i kartleggingsarketypen, og med å svare på spørsmålet *Er denne undersøkelsen utført?* med alternativene Ja eller Nei. 

## Navn på undersøkelse 
Det er definert et sett med bildediagnostiske undersøkelser. Her brukes SNOMED-CT koder for å definere undersøkelsen. Tabellen under viser kodene som er i bruk: 

| Kode      | Navn                    |
|-----------|-------------------------|
| 16310003  | Ultralyd                |
| 113091000 | MR                      |
| 77477000  | CT                      |
| 41747008  | Skjelettscintigrafi     |
| 450436003 | PET-CT-undersøkelse     |
| 71651007  | Mammografi              |
| 363679005 | Annen bildediagnostikk  |
| ???       | PET-MR-undersøkelse     |

> MERK: PET-MR-Undersøkelse har ikke SNOMED-CT kode. Hva gjør vi med den???? 

## Teknikk 
Teknikk er en annen dimensjon ved de bildediagnostiske undersøkelsene. De defineres med SNOMED-CT som angitt i tabellen under. 


| Kode       | Navn                                      |
|------------|-------------------------------------------|
| 726551006  | Kontrast mammografi                       |
| 241058008  | Forstørrelsesmammografi                   |
| 450566007  | Tomosyntese (DBT)                         |
| 1331946003 | CT med kontrast                           |
| 765172009  | Doppler ultrasound (procedure)            |
| 443631006  | Ultrasonography with contrast (procedure) |
| 433231002  | Contrast echocardiography (procedure)     |

## Kroppsdel som er undersøkt 
Kroppsdelene som undersøkes defineres med SNOMED-CT koder. Tabellen under viser de som er i bruk så langt. 


| Kode      | Navn                             |
|-----------|----------------------------------|
| 69536005  | Caput (hode)                     |
| 421060004 | Columna vertebralis (ryggrad)    |
| 51185008  | Thorax (brystkasse)              |
| 76752008  | Mamma (bryst)                    |
| 91470000  | Aksille                          |
| 39607008  | Lunge                            |
| 818983003 | Abdomen                          |
| 10200004  | Lever                            |
| 3120008   | Pleura                           |
| 12921003  | Pelvis (bekken)                  |
| 113192009 | Skjelett                         |


## Modellene oppsummert 

Opplisting er ment som en overordnet beskrivelse av strukturen i Template 

- `1..1` *OBSERVATION*  Kartlegging 
  - `1..1` *DV_CODED_TEXT*  Kartleggingsformål 
  - `1..1` *DV_CODED_TEXT* Er bildediagnostikk utført? 
  - `0..1` *DV_TEXT* Overordnet beskrivelse av bildediagnostikk 
  - `0..*` *CLUSTER* Per modalitet 
    - `1..1` *DV_CODED_TEXT* Modalitet 
    - `1..1` *DV_CODED_TEXT* Er modalitet utført?
    - `1..*` *DV_CODED_TEXT* Undersøkelsesnavn
    - `1..*` *DV_CODED_TEXT* Kroppsdel
    - `0..1` *DV_DATE* Dato
    - `0..1` *DV_TEXT* Resyme 
    - `0..*` *DV_CODED_TEXT* Teknikk 


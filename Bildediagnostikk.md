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


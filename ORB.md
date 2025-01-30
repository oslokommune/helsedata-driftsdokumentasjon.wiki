
![Oslo relasjonsbygger - Frame 3 (1)](https://github.com/user-attachments/assets/a1244360-5a06-4f34-96b8-a19ce15c6f82)



Løsning for tilkobling til Kjernejournal og Sectra PACS ved Oslo Universitetssykehus. Applikasjonen er tilgjengelig via applikasjonsfanen i CGM Vision. Applikasjonen mottar kontekstinformasjon fra CGM Vision i form av et kryptert query-parameter. Applikasjonenen benytter kontekstinformasjon fra CGM Vision for å konstruere en helsepersonellattest som beskrevet i nasjonalt [Tillitsarammeverk](https://github.com/NorskHelsenett/Tillitsrammeverk/blob/main/specs/informasjons_og_datamodell.md) og oppretter brukersesjon i Kjernejournal Portal eller SECTRA Webviewer. 
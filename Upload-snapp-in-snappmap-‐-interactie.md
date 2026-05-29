# Gebruik
De upload snapp in snappmap interactie is ontstaan uit de volgende user story:
>_"Ik wil als gebruiker een foto in de snappmap zetten die mijn leraar gister heeft gemaakt."_

## Uitleg van de interactie
* Foto maken
* Foto opnieuw maken als die niet goed gelukt is
* Foto uploaden

### De wireflow
<img width="866" height="471" alt="Screenshot 2026-05-29 at 17 20 53" src="https://github.com/user-attachments/assets/6179ead0-9ce4-4f7e-b2f3-e485dff9c187" />

### Gebruiks vriendelijkheid
De interactie heeft een loading state, dit is hele fijne feedback voor de gebruiker dat de upload bezig is. Ook is er na het succesvol uploaden een succes message. Mocht het uploaden een keer niet lukken door welke reden dan ook is er een failure message die laat zien dat het mis is gegaan.

https://github.com/user-attachments/assets/72730276-dcbb-4d3b-a997-d9ad718bb9c0


## Technische documentatie
De interactie is opgebouwd volgens het principe van Progressive Enhancement.

**Functional:** De basis bestaat uit HTML met server-side rendering. Als CSS en JavaScript niet beschikbaar zijn, kan de gebruiker nog steeds foto's uploaden en de succes/failure message bedienen.

**Reliable:** De basis is aangevuld met baseline CSS voor de huisstijl, zodat de interactie er op elk apparaat goed uitziet. Browsers die moderne CSS niet ondersteunen vallen terug op deze basisstijlen.

**Usable:** Met JavaScript is de loading state toegevoegd. Tijdens het verwerken verschijnt er een loader op de plek van de upload knop, zodat de gebruiker ziet dat er iets gebeurt.

**Pleasurable:** Als de interactie gelukt is, krijgt de gebruiker een melding te zien dat het gelukt is, ook is de nieuwe snapp direct te zien in het grid.


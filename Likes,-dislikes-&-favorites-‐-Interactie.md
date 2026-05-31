### Gebruik
De 'Likes, Dislikes & Favorites' interactie is ontworpen aan de hand van de [ontwerpen van de opdrachtgever](https://www.figma.com/design/0sXvjvqboOmfDuFMUcRHJh/2025snappthisDesign?node-id=0-1&p=f&t=21ybKVAKAuobbSfM-0). Er is eerst een _User story_ gemaakt om de interactie te kunnen onderzoeken.

>_"Ik wil als gebruiker kunnen liken of tomaten geven, daarnaast een ster kunnen geven, om een reactie te geven aan een Snapp."_

**Uitleg van de interactie:**

- Een hartje/like geven en verwijderen
- Een tomaat/dislike geven en verwijderen
- Kunnen switchen tussen een hartje/like en tomaat/dislike
- Een ster/favorite geven en verwijderen

Daarna is er een [wireflow/screenflow](https://www.figma.com/design/86Zlapr5O8PkjDQn2Xzz5v/SnappThis?node-id=87-4158&t=2w2im3NFJLpxOXPN-1) gemaakt van elke interactie. Vanuit de wireflows/ screenflows is er een [breakdown schets](https://www.figma.com/design/86Zlapr5O8PkjDQn2Xzz5v/SnappThis?node-id=415-136&t=2w2im3NFJLpxOXPN-1) gemaakt om te onderzoeken welke code er nodig zou zijn.

Om de interactie gebruiksvriendelijk te maken, zijn er twee visuele states toegevoegd: een _loading state_ en een _succes state_. De _succes state_ geeft de knop een kleur nadat een like, dislike of favoriet succesvol is geregistreerd. Daarnaast verschijnt er een popup wanneer de gebruiker wisselt tussen een like en een dislike. 

Voor de _loading state_ zijn er `...` toegevoegd op de plek van het getal, zodat de gebruiker weet waar hij moet kijken zodra de interactie is voltooid.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/3a9cfd2e-b747-471b-95c1-ddc5a94301ca" />

>_Loading & Succes state interactie_

<br>

<img width="500" alt="image" src="https://github.com/user-attachments/assets/23bca461-11e9-482d-9fd2-4f6dd79d1ab3" />

>_Loading & Succes state van dislike naar like interactie_

De gebruiker kan geen likes, dislikes of favorites geven aan zijn eigen Snapps, alleen aan die van andere gebruikers. Om dit duidelijk te maken zijn de knoppen uitgeschakeld en hebben ze een aangepaste kleur, zodat de gebruiker ziet dat de interactie niet bruikbaar is.

<img width="150" alt="image" src="https://github.com/user-attachments/assets/428d6f0a-38b8-486e-a534-7a789c531d90" />

>_Interactie is te gebruiken_

<br>

<img width="150" alt="image" src="https://github.com/user-attachments/assets/f29d7db7-0ca8-4cf2-99f9-01965e720279" />

>_Interactie is te gebruiken, gebruiker heeft een interactie gedaan_

<br>

<img width="150" alt="image" src="https://github.com/user-attachments/assets/9b29805a-e1b3-4182-a8b0-61c442de1e3d" />

>_Interactie is <ins>niet</ins> te gebruiken_

<br>

<img width="150" alt="image" src="https://github.com/user-attachments/assets/8b6ce433-5537-4272-a452-517cbb0ed7cd" />

>_Interactie is <ins>niet</ins> te gebruiken, andere hebben een interactie gedaan_

https://github.com/user-attachments/assets/be6a9711-252c-47bc-bd58-ab2a681515a7

### Technische documentatie
De interactie is opgebouwd volgens het principe van Progressive Enhancement.

**Functional:** De basis bestaat uit [HTML](https://github.com/MathijsN/pleasurable-ui/blob/482b63af413f7447d65b016e089800bd33dc07ab/views/partials/snapp-actions.liquid#L3-L57) met [server-side rendering](https://github.com/MathijsN/pleasurable-ui/blob/482b63af413f7447d65b016e089800bd33dc07ab/server.js#L332-L421). Als CSS en JavaScript niet beschikbaar zijn, kan de gebruiker nog steeds likes, dislikes en favorites geven.

**Reliable:** De basis is aangevuld met [baseline CSS](https://github.com/MathijsN/pleasurable-ui/blob/482b63af413f7447d65b016e089800bd33dc07ab/public/styles.css#L537-L637) voor de huisstijl, zodat de interactie er op elk apparaat goed uitziet. Browsers die moderne CSS niet ondersteunen vallen terug op deze basisstijlen.

**Usable:** Met [JavaScript](https://github.com/MathijsN/pleasurable-ui/blob/482b63af413f7447d65b016e089800bd33dc07ab/views/partials/snapp-actions.liquid#L86-L177) is de _loading state_ toegevoegd. Tijdens het verwerken verschijnen er `...` op de plek van het getal, zodat de gebruiker ziet dat er iets gebeurt.

**Pleasurable:** Als de interactie gelukt is, krijgt de knop een kleur en speelt er een [animatie](https://github.com/MathijsN/pleasurable-ui/blob/482b63af413f7447d65b016e089800bd33dc07ab/public/styles.css#L639-L651) af. Wisselt de gebruiker tussen een like en een dislike, dan verschijnt er een [popup](https://github.com/MathijsN/pleasurable-ui/blob/482b63af413f7447d65b016e089800bd33dc07ab/views/partials/snapp-actions.liquid#L59-L80) met een [fade-animatie](https://github.com/MathijsN/pleasurable-ui/blob/482b63af413f7447d65b016e089800bd33dc07ab/public/styles.css#L653-L703). 





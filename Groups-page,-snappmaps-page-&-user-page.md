## Gebruik
Deze 3 pagina's zijn gebaseerd op het [originele design van de opdrachtgever](https://www.figma.com/design/86Zlapr5O8PkjDQn2Xzz5v/SnappThis?node-id=45-136&p=f&t=VofhglaLwu7BF3bH-0).

Ze hebben allemaal geen interacties, maar het zorgt er wel voor dat je goed kan navigeren naar verschillende pagina's op de website/web-app. 

Hier zijn de designs:

- [Groups pagina](https://github.com/MathijsN/pleasurable-ui/issues/5#issue-4419356947)
- [Snappmaps pagina](https://github.com/MathijsN/pleasurable-ui/issues/9#issue-4419435963)
- [User-detail pagina](https://github.com/MathijsN/pleasurable-ui/issues/61#issue-4511512531)

<table>
  <tr>
    <td><img width="200" alt="Image" src="https://github.com/user-attachments/assets/dc5275e5-c0c7-4b91-8d42-ae3aa8d2c1f7"/></td>
    <td><img width="200" alt="Image" src="https://github.com/user-attachments/assets/e6be5b38-cb79-4bb1-a573-75ce4732517d" /></td>
    <td><img width="200" alt="Image" src="https://github.com/user-attachments/assets/507344dc-ac43-414c-b09d-e6fa9905b93a"/></td>
  </tr>
</table>

Verder hebben de groups en snappmaps pagina allebei active states, waardoor de tekst onder die group/snappmap veranderd naar "Add your snapp!", zodat je weet dat je daar een foto kan uploaden omdat de snappmap deadline daar nog niet is bereikt. Ook zijn er extra fallbacks toegevoegd voor het geval dat bepaalde groups nog geen gebruikers er in hebben zitten. Hetzelfde geldt voor snappmaps, maar dat is als er geen snappmaps bestaan in een group.

Op de user pagina word laten zien in welke groepen de ingelogde gebruiker zit, hoeveel likes/tomatoes/sterren de gebruiker totaal heeft gekregen, en hoeveel snapps de gebruiker heeft gemaakt in totaal in alle snappmaps waar de gebruiker lid van is. Ook word er per groep gekeken naar de snappmaps, er zijn maximaal 5 previews te zien van de snapps uit alle snappmaps waar die gebruiker lid van is, met de meest recente snapp als eerste in die preview-lijst.

## Technische documentatie
De pagina's zijn opgebouwd volgens het principe van Progressive Enhancement.

**Functional:** De basis bestaat uit HTML met server-side rendering. Als er geen internet verbinding is vastgelegd, dan krijgt de gebruiker een melding te zien dat er geen internet verbinding is.

<img width="200" height="375" alt="snappthis-dev onrender com_groups_squad-1i-1j(iPhone SE)" src="https://github.com/user-attachments/assets/80af985a-a715-4c31-8369-b897abd9f913" />

**Reliable:** De basis is aangevuld met baseline CSS voor de huisstijl, zodat de pagina's er op elk apparaat goed uit zien. Browsers die moderne CSS niet ondersteunen vallen terug op deze basisstijlen.

**Usable:** Er zijn geen loading states toegevoegd, de data laad snel genoeg waardoor de gebruiker niet lang hoeft te wachten voordat de website reageert.

**Pleasurable:** Er zit een view-transition tussen de pagina's, hierdoor is er een nette crossfade tussen de pagina's te zien.
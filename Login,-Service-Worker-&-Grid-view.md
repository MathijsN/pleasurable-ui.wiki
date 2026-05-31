# Login, Service Worker & Grid view


## Login

### Gebruik

Als je de app opent kom je meteen op de loginpagina als je nog niet bent ingelogd. Je vult je e-mail en wachtwoord in, klikt op **Login** en je gaat naar de homepage. Klopt het niet, dan zie je de melding *"Onjuist e-mail en/of wachtwoord"*. Klopt het wel, dan blijf je ingelogd dankzij een cookie.


<img width="264" height="430" alt="Loginpagina" src="https://github.com/user-attachments/assets/350c8577-0146-49af-b063-d0859fa26108" />

> Loginpagina

<img width="256" height="434" alt="Login met foutmelding" src="https://github.com/user-attachments/assets/66196912-797e-4045-9213-4e133e9be900" />

> Login met foutmelding

### Technische documentatie

De feature is gebouwd volgens het principe van Progressive Enhancement. Hierdoor werkt het inlogsysteem ook wanneer JavaScript of CSS niet beschikbaar is.

- Functional: De loginpagina wordt door de server klaargezet en naar de browser gestuurd. Het formulier wordt verstuurd naar de server, die controleert of de inloggegevens kloppen. Klopt het, dan wordt er een cookie gezet zodat je ingelogd blijft en kom je op de homepage. Klopt het niet, dan zie je de loginpagina opnieuw met een foutmelding.
- Reliable: De basis-styling van het logo, formulier, knop en foutmelding staat in een CSS-bestand, zodat de SnappThis-huisstijl meteen herkenbaar is, ook bij langzaam internet.
- Usable: De invoervelden geven feedback als er iets mist of fout is ingevuld. Labels zijn voor toegankelijkheid wel beschikbaar voor screenreaders, maar visueel verborgen.
- Pleasurable: Door de cookie hoef je niet bij elk bezoek opnieuw in te loggen. De foutmelding verschijnt onder het formulier zonder dat de hele pagina opnieuw laadt.

---

## Service Worker (PWA)

### Gebruik

De app werkt ook zonder internet. Bij het eerste bezoek wordt alles gecached (CSS, JS, fonts, logo's en de belangrijkste routes). Zonder verbinding zie je de melding *"Geen internetverbinding"* op de huidige pagina en blijft de app bruikbaar. Probeer je een pagina die niet gecached is, dan krijg je de offline fallback. Via het manifest kun je SnappThis installeren als app op je telefoon.

<img width="271" height="430" alt="image" src="https://github.com/user-attachments/assets/a88f217f-1ba6-4c89-9234-503e6a5d125c" />  

> Offline melding op de pagina 

<img width="269" height="408" alt="image" src="https://github.com/user-attachments/assets/85803060-8201-4549-8ddc-54f1e220ce87" />  

> Offline fallback pagina 

 
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/a085b08b-afd6-4b3b-ba05-73987c3f3372" />  

> SnappThis geïnstalleerd op het startscherm 

### Technische documentatie

De service worker is gebouwd in [public/sw.js](public/sw.js) en geregistreerd vanuit [public/script.js](public/script.js). Ook hier is Progressive Enhancement toegepast.

- Functional: De website werkt ook zonder service worker. Alle pagina's worden door de server gemaakt, dus als een browser geen service workers ondersteunt blijft de app werken.
- Reliable: Bij het eerste bezoek slaat de service worker een vaste lijst met bestanden en pagina's op in de browser. Bij een nieuwe versie worden oude opslagen opgeruimd, zodat de gebruiker altijd de juiste bestanden krijgt.
- Usable: Bij elk verzoek wordt eerst de opgeslagen versie getoond en op de achtergrond gecheckt of er een nieuwe versie is. Alleen ophaal verzoeken worden bewaard, formulieren niet, om fouten met bijvoorbeeld de login te voorkomen. Daarnaast luistert de app naar de verbindingsstatus en toont of verbergt de offline-melding automatisch.
- Pleasurable: Door het manifest is SnappThis installeerbaar als app op je telefoon, met eigen kleuren, iconen en een shortcut. Zonder verbinding krijg je een offline melding in plaats van een standaard foutpagina.

---

## Grid view wisselaar

### Gebruik

In de header van een snappmap zit een grid icoon. Klik je erop, dan opent een popover met vijf opties: **XLarge**, **Large**, **Medium**, **Small** en **List**. De actieve optie krijgt een vinkje en het icoon in de header verandert mee, zodat je altijd ziet welke view aanstaat. De *List* view toont snapps in een verticale lijst, de andere views in een raster van 2 tot 5 kolommen.

<img width="271" height="429" alt="image" src="https://github.com/user-attachments/assets/8621d2ed-1df5-4c66-800f-6bb452336703" />  

> Popover-menu met de vijf view opties 


<img width="269" height="420" alt="image" src="https://github.com/user-attachments/assets/75ca1238-a895-4b2c-bda5-4048d9fa0b05" />  

> Small grid view met 5 kolommen

<img width="267" height="431" alt="image" src="https://github.com/user-attachments/assets/6027c80b-2268-4810-8b6f-8fe9fa96d427" /> 
 
> List view met details per snapp 

### Technische documentatie

Ook deze feature volgt het principe van Progressive Enhancement. Het grid werkt altijd, en JavaScript voegt alleen de mogelijkheid tot wisselen toe.

- Functional: De snapps worden door de server klaargezet in een grid. Zonder JavaScript zie je standaard de Large view, een prettige standaardweergave voor de meeste gebruikers.
- Reliable: Voor elke view (XLarge, Large, Medium, Small en List) is in het CSS-bestand een eigen aantal kolommen ingesteld. Hierdoor blijft het raster altijd netjes uitgelijnd, ongeacht het scherm.
- Usable: De wisselaar luistert naar clicks op de knoppen in het menu en zet de gekozen view direct op het grid. De actieve knop krijgt een vinkje. Voor het menu zelf wordt de Popover API van de browser gebruikt, zodat er geen extra library nodig is.
- Pleasurable: Wanneer je een andere view kiest, verandert het icoon in de header mee. Daarnaast is er een animatie waarmee de grid-items soepel verschijnen, en is er rekening gehouden met gebruikers die animaties hebben uitgezet.

Bij deze werklog heb ik een dagelijkse bericht vermeld op welke dag wat ik heb ik heb gemaakt.

### Quick navigate

- [Dag 1 | Sprint 10](#dag-1--sprint-10)
- [Dag 2 | Sprint 10](#dag-2--sprint-10)
- [Dag 3 | Sprint 10](#dag-3--sprint-10)
- [Dag 4 | Sprint 10](#dag-4--sprint-10)
- [Dag 5 | Sprint 10](#dag-5--sprint-10)
- [Dag 6 | Sprint 10](#dag-6--sprint-10)
- [Dag 7 | Sprint 10](#dag-7--sprint-10)
- [Dag 8 | Sprint 10](#dag-8--sprint-10)
- [Dag 9 | Sprint 10](#dag-9--sprint-10)
- [Dag 10 | Sprint 10](#dag-10--sprint-10)
- [Dag 11 | Sprint 10](#dag-11--sprint-10)
- [Dag 12 | Sprint 10](#dag-12--sprint-10)
- [Dag 13 | Sprint 10](#dag-13--sprint-10)
- [Dag 14 | Sprint 10](#dag-14--sprint-10)
- [Dag 15 | Sprint 10](#dag-15--sprint-10)
- [Dag 16 | Sprint 10](#dag-16--sprint-10)
- [Dag 17 | Sprint 10](#dag-17--sprint-10)
- [Dag 18 | Sprint 10](#dag-18--sprint-10)

# WerkLogs

## Dag 1 | Sprint 10

> Geen commits op deze dag

Vandaag hebben we een workshop gehad over _User Experience_. Hierbij hebben les gehad over hoe je een website kan verrijken en met _usability_ te verbeteren voor de website. De focus van deze sprint ligt op performance en client-side scripting

Ik ben begonnen met de sprint planning. Hierbij probeer ik de documentatie top te maken zodat dit er goed en duidelijk uitziet. 
Deze pagina's heb ik allemaal bijgewerkt:
- [1. Analyse 🔎](https://github.com/driezie/user-experience-enhanced-website/wiki/1.-Analyse-%F0%9F%94%8E)
- [2. Ontwerpen ✏️](https://github.com/driezie/user-experience-enhanced-website/wiki/2.-Ontwerpen-%E2%9C%8F%EF%B8%8F)
- [3. Bouwen 🛠️](https://github.com/driezie/user-experience-enhanced-website/wiki/3.-Bouwen-%F0%9F%9B%A0%EF%B8%8F)
- [4. Testen 🧪](https://github.com/driezie/user-experience-enhanced-website/wiki/4.-Testen-%F0%9F%A7%AA)
- [5. Integreren 📈](https://github.com/driezie/user-experience-enhanced-website/wiki/5.-Integreren-%F0%9F%93%88)

En natuurlijk update ik elke dag mijn [Werklog 📅](https://github.com/driezie/user-experience-enhanced-website/wiki/Werklog-%F0%9F%93%85)

Ik heb gekozen om mijn heart functionaliteit die ik in de eerdere sprints heb gemaakt om deze te verbetere. Hierbij wil ik een javascript functie erin toevoegen zodat de pagina niet refreshed als je op de like knop drukt, hierbij kan het zijn (ik weet nog niet zeker) om een loading icon erbij toe te voegen zodat je kunt zien dat de functionaliteit aan het laden is. Eigenlijk wil ik ervoor zorgen dat je het meteen ziet dat het is geladen maar ik weet nog niet precies hoe ik dit wil laten werken. Ook wil ik laten voor zorgen dat mijn error en succes state een bericht krijgt op desktop maar ook op mobiel dat het succesvol is toegevoegd aan je gelikete playlists.

Ik wil ook mijn hele ontwerp verbeteren omdat ik voor mijn feedback van mijn midterm de feedback heb gekegen dat mijn responsibility niet goed was en deze wil ik verbeteren.


## Core web vitals
Nadat we deze sprint planning hebben gehad krijgen we les over de deeltaak van Core web vitals. Met deze deeltaak gaan we websites testen of de websites nog wel iets kunnen als javascript uit staat of als je slechte internet hebt.

Hij verteld dat als je een snelle website hebt op alle devices dat het een goed effect kan hebben op de omzet met het "bedrijf". Web forpance verteld hoe snel een pagina laad en renderd ein een web browser. Dit is maar 1 voorbeeld maar er zijn nog veel meer.

Hij verteld over de verschillende core web vitals zoals LCP, INP, CLS. Hierin wordt verteld wat dit is en wat dit met je website doet. Dit zit allemaal in je Lighthouse waar we al eerder gebruik van maken.

Door middel van PageSpeedInsights krijg je veel meer informatie hoe de website je data renderd en hoe je performance is. Als je hier slecht bij haalt zorgt dit ervoor dat de pagina minder wordt aangeraden door google zelf.

Vrijdag bespreken
Hierbij moeten we een performance test doen op verschillende pagina's vanuit je directe omgeving. Ik heb alle resultaten op mijn wiki beschreven in de repo van [break-the-web](https://github.com/driezie/break-the-web/wiki/Performance-testen). Op deze dag heb ik er 3 gemaakt dit zijn:

- [Performance test & Internet snelheid](https://github.com/driezie/break-the-web/wiki/Performance-testen#performance-test--internet-snelheid)
- - [Desktop Performance](https://github.com/driezie/break-the-web/wiki/Performance-testen#desktop-performance)
- - [Mobiel Performance](https://github.com/driezie/break-the-web/wiki/Performance-testen#mobiel-performance)
- [Afbeeldingen](https://github.com/driezie/break-the-web/wiki/Performance-testen#afbeeldingen)
- [Kleur & Kleurenblind](https://github.com/driezie/break-the-web/wiki/Performance-testen#kleur--kleurenblindsheid)

### wat heb je allemaal gedaan vandaag?
- [x] **[DOC]** Instructies gelezen vanuit [docs/instructions.md](https://github.com/driezie/connect-your-tribe-profile-card/blob/main/docs/INSTRUCTIONS.md)
- [x] **[DOC]** Wiki start geschreven vanuit de feedback die ik heb gekregen in mijn semester en oudere repo's
- [x] **[DOC]** Wiki gestart voor het testen van de break-the-web op de website van TweeVV [Bekijk alle informatie hier](https://github.com/driezie/break-the-web/wiki/Performance-testen)

## Dag 2 | Sprint 10

Vandaag heb ik thuis gewerkt. Ik ben hierbij begonnen met het nieuwe ontwerp herbouwen die ik in mijn vorige sprints heb gemaakt. Hierbij heb ik eigenlijk mijn hele styling opnieuw gemaakt en nieuwe css verbeterd. Nu heb ik al een heel goed nieuw ontwerp geprogrameerd.

Met dit ontwerp heb ik verschillende fixes toegevoegd aan de website. Nu kan je duidelijk zien wat je wel en niet geliked hebt. Deze krijgen een rood hartje en de andere een leeg hartje. Hierdoor kan je door de playlist ontwerp verschillende playlists zien. In dit voorbeeld zie je hoe ik dit heb gedaan:
```js
<% if (item.liked == true) { %>
    <img src="/svg/heart-filled.svg" alt="heart icon">
<% } else { %>
    <img src="/svg/heart.svg" alt="heart icon">
<% } %>
```
[Link naar code](https://github.com/driezie/user-experience-enhanced-website/blob/3c588b9c9fb99bdbc6e81aeac7dbfb7cc1dd7e77/views/components/playlist-card.ejs#L27-L33)


Nu heb ik ook toegevoegd dat als er geen items in de playlist staan dat de gehele lijst van "Liked playlists" weg gaat. Hier kan je het voorbeeld zien door middel van 
```js
<% if (liked.length > 0) { %>
   // Hier staat de lijst met de gelikte playlists
<% } %>
```

[Link naar code](https://github.com/driezie/user-experience-enhanced-website/blob/3c588b9c9fb99bdbc6e81aeac7dbfb7cc1dd7e77/views/index2.ejs#L101-L108C17)

Wat ik nog niet heb gedaan is dat als je een filled of niet filled hartje hetzelfde functie gebeurd, namenlijk dat het hartje wordt toegevoegd maar ik moet nog een functie maken die er voor zorgt dat de gelikte playlist weg gaat.

Vandaag hebben we een workshop gehad over _User Experience_. Hierbij hebben les gehad over hoe je een website kan verrijken en met _usability_ te verbeteren voor de website. De focus van deze sprint ligt op performance en client-side scripting

### wat heb je allemaal gedaan vandaag?
- [x] **[CODE]** Complete nieuwe CSS styling toegevoegd om beter verschil tussen css stylings te geven (verminderen van code)
- [x] **[CODE]** Gestart met het opnieuw bouwen van de homepage (index.ejs) van de website
- [x] **[CODE]** Playlist wordt automatisch toegevoegd als er 1 of meer playlists zijn toegevoegd.
- [x] **[CODE]** Fix op de hart iconen die nu volledig rood wordt als het geliked is.
- [x] **[DOC]** Mijn werklog geschreven van vandaag

## Dag 3 | Sprint 10

Vandaag hebben we met de powerpoint van krijn geleerd om een layout shift te voorkomen, hierbij gaf hij een hele goeie voorbeeld voor fotos dat je hier in de html een height en width kon meegeven. De api van Directus zorgt ervoor dat je met de fields een `image.width` en `image.height` kan meegeven. Door dit te gebruiken moet ik ook de `image` veranderen naar `image.id` zodat het alleen de id ophaald. Dit kan ik doen door middel van:
```js
/tm_playlist?fields=image.id,image.height,image.width
```

Dit is mijn oude html
```ejs
<img class="logo" src="link-naar-url/<%= item.image.id %>" alt="<%= item.title %>">
```

Dit is mijn nieuwe en geupdated code voor mijn html:
```ejs
<img class="logo" src="link-naar-url/<%= item.image.id %>" alt="<%= item.title %>" height="<%= item.image.height %>" width="<%= item.image.width %>">
```

Bron naar Teams: [teams.microsoft.com/l/message/36acc199cef449a0b9afff689a00e716](https://teams.microsoft.com/l/message/19:36acc199cef449a0b9afff689a00e716@thread.tacv2/1713344112171?tenantId=0907bb1e-21fc-476f-8843-02d09ceb59a7&groupId=573223a6-e18f-4082-95b3-37dfd152c8a2&parentMessageId=1713344112171&teamName=FDND%202324&channelName=Sprint%2010%20-%20User%20Experience&createdTime=1713344112171&allowXTenantAccess=false)

Ook heb ik verschillende aanpassingen gemaakt om client side een like button te laten werken


Voor het laatst heb ik ook een update gedaan aan mijn responsiveheid van mijn website. Ik kon niet scrollen op mobiel en de scrollbar in de content van de playlist lijst zat vast. Deze heb ik verstopt door de value `auto` eraan te geven

### wat heb je allemaal gedaan vandaag?
- [x] **[FIX]** Layout shift gefixed op fotos
- [x] **[FIX CSS]** Responsive fix css


## Dag 4 | Sprint 10
Vandaag heb ik een betere look gekeken naar de back-end van mijn code. Technisch gezien werkt alles maar het is niet geoptimaliseerd, ziet er niet uit, geeft slechte comments en is gewoon heel onduidelijk. Ik ben deze dag flink bezig geweest met het optimaliseren van de code (zie commit ). Ik ben hier nog niet mee klaar maar ik wil hier morgen nog verbeteringen aan maken zodat alles werkt.

Ik heb het hele bestand met de slugs verwijderd omdat ik dit gewoon in mijn js bestand wil hebben en ik heb gekozen voor id's en geen slugs meer omdat ik dat een stuk overduidelijker vind. Deze moet ik dus ook in mijn card zelf aanpassen.

### Wat heb je allemaal gedaan vandaag?
- [x] **[BACK-END]** Bezig geweest met een hele nieuwe change/update/fix voor de back-end hoe de website wordt geladen door midden van like buttons en liked playlists

## Dag 5 | Sprint 10

Voor dat we les hebben gehad heb ik alles nog geforkt van mijn github, alleen kwam ik erachter dat ik nog wat dingen gad geprogrameerd op mijn computer. Dit heb ik zo goed mogelijk in mijn code gefixed.

Ik heb ook meteen mijn wiki verbeterd door mijn figma ontwerpen daarop te zetten. Ook heb ik al een deel van mijn code laten zien in het bouwen.

Vandaag hebben we een code/design review gehad. 

Eerst hadden we een presentatie moeten geven over wat onze de problemen op de website waren op de websites die we al hadden gedaan, daarbij haalde justus alle informatie uit en heeft dat beschreven bij onze bewijslast.

Daarna hadden we weer een presentatie en moesten we iedereen feedback geven door middel van issues over nodejs en rooting, daarna over je HTML en daarna je CSS. Hierover hebben we het issue formaat moeten gebruiken. Ik heb vervolgens deze gemaakt:


- [Code review - CSS](https://github.com/Mossati/user-experience-enhanced-website/issues/3)
- [Code review - HTML (ejs)](https://github.com/Mossati/user-experience-enhanced-website/issues/2)
- [Code review - Node & Express (server.js)](https://github.com/Mossati/user-experience-enhanced-website/issues/1)

Ik heb toen ook deze issues van hem gekregen
- [Generieke CSS bovenaan en specifieke daaronder](https://github.com/driezie/user-experience-enhanced-website/issues/4)
- [Minder gebruik maken van DIV elementen](https://github.com/driezie/user-experience-enhanced-website/issues/3)
- [Meer comments in de Node/Express code](https://github.com/driezie/user-experience-enhanced-website/issues/2)

***
Daarna heb ik de portflow feedback gegeven aan hem over het "ontwerp" fase. Dit was:

> S10: 2.4.2 Schetsen & Analyse

**Zijn er kaders getrokken voor de schermen?**
- Ja, dit ziet er allemaal goed uit. Je ziet duidelijk een verschil tussen de telefoon en desktop alleen mis ik nog daartussen, heb je ook een tablet versie?

**Zien de schetsen er goed uit?**
- Ja, je hebt een goeie figma ontwerp gemaakt. Hierbij zie ik duidelijk wat voor functie wat heeft en alles staat goed beschreven. Je hebt voor deze sprint gekozen voor een Figma ontwerp, dit is best goed zodat alles er strakjes eruit ziet.

**Zijn de schetsen rechtop?**
- Ja, spreekt voor zich maar ja.

**Maak je gebruik van kleuren voor verschillende onderdelen?**
- Ja je maakt hier duidelijk verschil van wat je ziet als bijvoorbeeld de persoon niet ingeladen wordt en laat duidelijk zien dat de blauwe knoppen belangrijker zijn dan de grijze knoppen.

**Zijn de teksten leesbaar?**
- Ja, alleen kunnen belangrijke dingen zoals de prijs wel ietjes groter. Deze informatie is belangrijker dan de beschrijving of andere dingen. Probeer hier dus de font te vergroten.

**Is hier een duidelijke hiërarchie toegepast?**
- Ja. Dit ziet er voor de rest goed uit. Je hebt verschillende hiërarchieën toegepast.

**Zijn er geschetste afbeeldingen in plaats van kruizen**
- Ja, je hebt hier mooi gebruik gemaakt van echte voorbeelden. Bij de personen alleen kon je wel een voorbeeld gebruiken want ik weet niet zo snel wat de circel is bij de "naam" (bovenaan bij telefoon en links bij desktop)

***

## Dag 6 | Sprint 10

Vandaag hebben we les gekregen over hoe we goed gebruik kunnen maken van loading animations/states en hoe je dit goed in je project kan maken.


Ik heb eerst gekeken naar wat er zou gebeuren als de pagina lanzaam inlaade. Ik had nogsteeds last van layout shifts. Dit kwam omdat als er geen foto is is er geen height en width gegeven aan de image. Deze ga ik bewerken zodat deze altijd de height krijgt die hij nodig heeft:

// code met die height code


Ook heb ik er voor zorgt dat mijn Vercel waarmee ik mijn applicatie bouw weg is zodat ik geen rare errors krijg. Door Vercel resette de server de hele tijd als je de pagina opnieuw opened. Dit is nu gefixed zodat ik de "liked playlists" kan maken en zorgen dat je dit op kan slaan. Door deze actie moet ik wel helaas een nieuwe manier vinden hoe ik mijn websites kan deployen door midden van `node`.

Ik heb voor de rest alle codes compleet opnieuw beschreven en allemaal comments geplaatst bij alle belangrijke punten.

Ook had ik nog even de Portflow aangevuld van wat Berat mij had verteld.

Justus had ook gemeld om mijn feedback punten die ik bij checkpoint _2.1.3 Breaking the web S10_ toe te passen aan mijn bestaande project. Hier is wat hij had geschreven:

***

**2.1.3 Breaking the web S10:** Schokkend om te zien hoe slecht veel sites die jullie onderzochten, dit zijn websites die in het wild te vinden zijn. Jij, als frontender, draagt de verantwoording om het web beter te maken. Daarom besteed je bij jouw aankomende leertaak aandacht aan de volgende zaken:

**HTML**
- Geef foto’s altijd een alt attribuut
- Geef afbeeldingen een hoogte
- Gebruik src/sizeset om images responsive aan te bieden
- Gebruik moderne bestandsformaten voor images (webp/avif)
- Gebruik duidelijke namen voor links
- Zorg voor een goede tabvolgorde en toegankelijke componenten
- Geef componenten labels zodat je met een screenreader weet waar je bent
- Gebruik een skip-to-content link om je navigatie over te slaan

**CSS**
- Zorg voor focus-states zodat je al tab-end weet waar je bent
- Gebruik een fall-back chain met een generic font op het einde
- Check responsiviteit, zorg er voor dat break-points logisch werken
- Geef afbeeldingen standaard een achtergrondkleur om witruimte te voorkomen
- Geef visuele feedback over de actieve link in het menu (zonder .js)

**JS**
- Zorg dat de site zonder javascript ook werkt
- Gebruik een modal ipv. een popup met javascript
- Zorg dat video elementen ook zonder javascript werken
- Zorg voor een goed contrast tussen tekst en achtergrond
- Optimaliseer javascript (maak het niet te groot)
- Gooi ongebruikte code weg
- Zorg dat functionaliteit als filteren/zoeken ook werkt zonder javascript
***

Ik wil de laatste paar weken mijn volledige focus zetten om dit te verbeteren. Ik heb bij sommige punten al dat ik dit al doe maar ik wil zo veel mogelijk punten kunnen halen om een goeie website te kunnen laten presenteren.

Met programeren heb ik mijn hele back-end opnieuw zitten maken en je kan door door het resetten van je node server de data ook resetten. Ik heb ook nu een nieuwe functie gemaakt die er voor zorgt dat de data ook tijdelijk opgeslagen wordt en niet via een apparte .json bestand:

```js

// Bekijkt of het item al geliked is
if (favourites.includes(itemId)) {
    // Verwijderd item uit liked items
    favourites = favourites.filter(item => item !== itemId);
} else {
    // Voegt item toe aan liked items
    favourites.push(itemId);
}

```









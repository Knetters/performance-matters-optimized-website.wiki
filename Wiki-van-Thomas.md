## Analyseren
Sanne, Milan en ik hebben tijdens de start van het project meteen de rollen verdeeld. Op een [team canvas](https://github.com/Knetters/performance-matters-optimized-website/wiki/Gezamenlijke-wiki-%F0%9F%91%A8%E2%80%8D%F0%9F%91%A9%E2%80%8D%F0%9F%91%A6#teamcanvas) heeft Sanne neergezet wat we allemaal besproken hadden met elkaar. We hebben afgesproken dat ik verantwoordelijk zou zijn voor de backend, data, het grid en de partials die in het grid zouden komen. Omdat ik het niet erg vind om aan de server kant te werken heb ik hier geen problemen mee gehad.

We moesten wel even bedenken hoe we het gingen aanpakken. Milan en ik hadden al in een eerdere sprint aan deze opdrachtgever gewerkt maar Sanne was nieuw in het team. We hebben besloten helemaal overnieuw te beginnen. We hebben van beide projecten goede aspecten meegenomen die in het ontwerp verder doorgevoerd in een nieuw jasje. 

## Ontwerpen
Het was niet mijn taak om te gaan ontwerpen. Sanne heeft een aantal schitterende [ontwerpen](https://github.com/Knetters/performance-matters-optimized-website/wiki/Gezamenlijke-wiki-%F0%9F%91%A8%E2%80%8D%F0%9F%91%A9%E2%80%8D%F0%9F%91%A6#figma) gemaakt waar we als team heel blij mee waren. We hebben er een uitgekozen en we zijn daar op door gaan werken.

Toen ik met de teams pagina bezig was had ik daar geen ontwerp voor. Omdat we al een begin gemaakt hadden aan de living styleguide kon ik wel een goed beeld krijgen van de toekomstige styling van de teams pagina. In een paar van de ontwerpen van de index pagina stonden blokken met statistieken. Ik had wat inspiratie opgedaan van de andere ontwerpen en toen ben ik ook gaan ontwerpen. [Hier](https://rich-gray-barnacle-slip.cyclic.app/teams) is te zien hoe het er uit ziet en je kan er uit terug zien dat het met de zelfde ontwerp keuzes gemaakt is als de index pagina.

## Bouwen
Ik vond het bouwen heel leuk deze sprint. Omdat Milan en ik al een dashboard gemaakt hadden hoefde we niet voor alles het wiel opnieuw uit te vinden. Dit zorgde er voor dat we snel aan de slag konden gaan aan de dingen die we graag wilde hebben. We konden ons meer focussen op de feedback die we gekregen hadden afgelopen sprint en we hadden natuurlijk de ruimte om een goed na te denken over proformance.

Het bouwen begon met het maken van de layout die in de ontwerp fase ontworpen was. We hebben er voor gekozen om de pagina te splitsen in een sidebar en een main gedeelte. In de main zit het grid van de pagina. Elk onderdeel van het grid is een partial zodat je uiteindelijk geen groot document krijgt. 

Zo ziet het er uit in het grid:
```
<section class="title-bar">
    <%- include('./partials/gameTitle') %>
</section>
```

### Laadscherm
Ik heb een laad state gemaakt op de website zodat de gebruiker een idee heeft dat de server nog bezig is wanneer er data nog niet ingeladen is. Ik heb een overlay gemaakt in de ejs:
```
<div id="loading" class="loading-screen">
      <img src="/static/img/frisbee.webp">
</div>
```
Doormiddel van client side JavaScript heb ik dit element kunnen tonen tot dat de content op de pagina volledig geladen is:
```
// Loading screen
window.addEventListener('load', function () {
    const loadingPage = document.querySelector('#loading');
    loadingPage.style.display = 'none';
});
```
Daarnaast is het ook nog eens een frisbee die rond draaid. Hoe leuk is dat!

Tijdens het posten was er iets nieuw in de rest API bijgekomen. Je had nu ook de optie om een plaatje toe te voegen. De post route moest dus een klein beetje worden aangepast. Dit was echt heel snel opgelost. Het was wel lastig om de nieuwe data zichtbaar te krijgen wanneer er gepost werd. Ik heb veel geprobeerd en uiteindelijk ben ik tot een oplossing gekomen.

```
// Fetch the updated data from the API
const [newData1, newData2, newData3, newData4, newData5] = await Promise.all(urls.map(fetchJson));
const newData = { data1: newData1, data2: newData2, data3: newData3, data4: newData4, data5: newData5 };
```
In de /teams route haal je dan nog eens de nieuwe data op en zo komt de nieuwe speler ondanks het delay van de API toch in de view te staan.

## Testen
Tijdens het posten is er een hoop getest. In eerste instantie kwam de nieuwe data niet goed binnen. Ook moest je alle data die gevraagd wordt pushen. Ook als je die data niet wil opslaan. Voor het toevoegen van een speler heb je niet altijd een vraag en een antwoord als je alleen maar een nieuwe speler wil toevoegen.

## Integreren
We hebben in één branch gewerkt. Omdat we meestal allemaal in een eigen partial werkte ging dit met weinig merge conflicten. GitHub zorgt er dus voor dat we onze code op één plek kunnen zetten. Doormiddel van Cyclic kunnen we de server omgeving runnen en een live versie van ons project publiceren.
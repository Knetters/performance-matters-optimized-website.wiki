## Analyseren
### Opdracht
UltiTV wil graag een redesign voor hun commentators dashboard om tijdens wedstrijden de score bij te houden en zichzelf in te lezen over de informatie van de spelers. De bedoeling in deze sprint is om rekening te houden met de performance van de website, zodat bijvoorbeeld de laad snelheid niet vervelend is voor de gebruiker. 

### Userstory

1. As a commentator I want to be able to see the basic details about a single game I will be commentating on, so that I can prepare in advance <br>
2. As a commentator I want to be able to see information about a player, so I can enrich my commentary during the live stream.

### Definition of done

<img width="934" alt="Schermafbeelding 2023-05-10 om 10 49 34" src="https://github.com/sannevanseeventer/the-web-is-for-everyone-interactive-functionality/assets/112857444/ac3b7263-9412-442e-bf38-a26edd76484c">

### Teamcanvas
Voor deze sprint hebben wij gezamenlijk een teamcanvas ingevuld. We hebben hierdoor een fijne start gemaakt met het verdelen van de rollen en inzicht in de verwachtingen van elkaar. 

<br>

![ultitvv-42](https://github.com/sannevanseeventer/the-web-is-for-everyone-interactive-functionality/assets/112857444/216eae78-5006-42fb-9b90-aa669315239a)

### Inspiratie
<img width="871" alt="image" src="https://user-images.githubusercontent.com/112857190/232467729-9414d66e-d0e0-46ee-91a4-79bc063b1785.png">
<img width="869" alt="image" src="https://user-images.githubusercontent.com/112857190/233025978-de97fb36-0e96-44bb-95cd-0dc096ddabcb.png">
<img width="744" alt="Screenshot 2023-04-19 at 11 39 21" src="https://user-images.githubusercontent.com/60781257/233035551-176a58c0-627a-46ae-8b2c-0a1ffc1d2544.png">

## Ontwerpen
### Firma ontwerp mengsel
<img width="811" alt="Schermafbeelding 2023-04-21 om 10 49 19" src="https://user-images.githubusercontent.com/112857444/233591463-d92687f7-ced2-47d4-a38e-6fd2e1042a5d.png">

<img width="691" alt="Schermafbeelding 2023-04-25 om 15 45 37" src="https://user-images.githubusercontent.com/112857444/234296694-a4518045-213d-460e-8884-3444c51b2dec.png">

<img width="682" alt="Schermafbeelding 2023-04-25 om 15 45 27" src="https://user-images.githubusercontent.com/112857444/234296712-e85e0f74-b273-4385-9ef3-bc79bbcc8788.png">


## Bouwen
### Layout
Het bouwen begon met het maken van de layout die in de ontwerp fase ontworpen was. We hebben er voor gekozen om de pagina te splitsen in een sidebar en een main gedeelte. In de main zit het grid van de pagina. Elk onderdeel van het grid is een partial zodat je uiteindelijk geen groot document krijgt. 

Zo ziet het er uit in het grid:
```
<section class="title-bar">
    <%- include('./partials/gameTitle') %>
</section>
```
Hier is te zien hoe de layout er in het begin uit zag:
<img width="1440" alt="Screenshot 2023-04-21 at 12 50 09" src="https://user-images.githubusercontent.com/60781257/233618274-9379e605-6080-491c-ac4d-a7e6c28f09a6.png">

Het grid is in de loop van de tijd wel een beetje veranderd. Zo hebben we nu een ander ontwerp voor de grote score en de plaatjes van de teams. We hebben uiteindelijk de taken verdeeld zodat iedereen tenminste twee partials kon gaan maken voor in het grid. Dit werkte goed omdat je een eigen bestand had waar je in kon werken en je wist dan ook precies wat je te doen stond. 

### Data
We hebben met verschillende data gewerkt. We konden niet genoeg data uit de rest API halen dus we hebben de losse JSON bestanden gebruikt. Die waren aan het begin van de vorige sprint geleverd. Hier stond data in over de wedstrijd en over de spelers die in de wedstrijd speelde met een puntentelling. Dat had de rest API allemaal niet. Alleen om spelers te posten was het nodig om de rest API te gebruiken.

Omdat we met meerdere API's toemaken hadden hebben we een stukje code hergebruikt uit het vorige project van Ulti.TV.
```
// Wait for all the data to load and map it.
const [data1, data2, data3, data4, data5] = await Promise.all(urls.map(fetchJson));
// Combine the url into one data type to send in the view.
const data = {data1, data2, data3, data4, data5};
```
Op deze manier kan je meerdere API's gebruiken en wacht de server tot dat alle data geladen is voordat die wordt meegestuurd naar de view.

Tijdens het posten van de spelers liepen we tegen een probleem aan. Elke keer als je een speler postte werd de data niet ververst en kon je de nieuwe speler niet zien tot dat je de server opnieuw opstartte. Dit was natuurlijk een beetje vervelend. Dit is uiteindelijk wel opgelost. In de post route maak de nieuwe ververste data aan en die stuur je mee in de view wanneer je terug gestuurd wordt naar de pagina nadat je gepost hebt. Het is een variatie op de eerdere methode:
```
// Fetch the updated data from the API
const [newData1, newData2, newData3, newData4, newData5] = await Promise.all(urls.map(fetchJson));
const newData = { data1: newData1, data2: newData2, data3: newData3, data4: newData4, data5: newData5 };
```

In de /teams route haal je dan nog eens de nieuwe data op en zo komt de nieuwe speler ondanks het delay van de API toch in de view te staan. 

### Neppe data
In de teams pagina zit een hoop neppe data. Dingen zoals de win-loss ratio en de games played is nep en komt niet uit de API. Toch dachten we wel dat het leuk zal zijn als deze informatie beschikbaar was en dat er dan plek voor was. Het maakt de pagina voller en zorgt voor een completer geheel.

### Active page
Als kers op de taart wilde we de huidige pagina in het menu een kleurtje geven. Dit werkt anders dan we gewend waren dus daar moesten we nog wat aandacht aan besteden. Uiteindelijk hebben we op het internet een oplossing gevonden hiervoor. In de server omgeving geef je een variable mee. `response.render('teams', {...data, active: '/teams'});` Je zegt hier; Het variabel teams is **active**. In de EJS doe je dan dit: `<button class="menu-button<% if(active == '/teams' ) { %> active-page<% } %>">` Als teams **active** is dan geef je een speciale class mee. In de CSS kan je die class dan opmaken zodat je alleen het element die de active-page class heeft opmaakt.

## Testen
Tijdens het posten is er een hoop getest. In eerste instantie kwam de nieuwe data niet goed binnen. Ook moest je alle data die gevraagd wordt pushen. Ook als je die data niet wil opslaan. Voor het toevoegen van een speler heb je niet altijd een vraag en een antwoord als je alleen maar een nieuwe speler wil toevoegen.

De vorm van de partial met de score er in is anders dan de rest van de partials. Dit komt omdat het een SVG bestand is. Het was heel erg passen en meten omdat niet overal de gap even breed was. Het heeft veel testen en veel CSS'en gekost om dit op te lossen maar uiteindelijk is dit gelukt.

## Integreren
We hebben in één branch gewerkt. Omdat we meestal allemaal in een eigen partial werkte ging dit met weinig merge conflicten. GitHub zorgt er dus voor dat we onze code op één plek kunnen zetten. Doormiddel van Cyclic kunnen we de server omgeving runnen en een live versie van ons project publiceren.

![image](https://user-images.githubusercontent.com/60781257/234695708-a39c1ead-9a30-4be7-a1e3-b39f725bb977.png)
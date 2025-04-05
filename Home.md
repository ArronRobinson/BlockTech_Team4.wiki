# Welcome to the BlockTech_Team4 wiki!

We gaan een website maken waarbij je vanuit je hobby's en interesses podcast suggesties krijgt, deze podcasten willen we ook kunnen openen met Spotify. We hadden meerden ideeën die we misschien zouden uitwerken, zo hadden we bijvoorbeeld ook het idee om een game of een boek matching website te maken. Toch hebben we gekozen om het over podcasten te maken, omdat onze interesse daar meer lag.


## Code regels
Na de derde week zijn me wet z'n 4e gaan zitten en met elkaar besproken wat we van erlkaar verwachten kwa coden regels. Uiteindelijk zijn we hier op gekomen.

Om consistentie en leesbaarheid in onze code te waarborgen, hanteren we de volgende afspraken:
1. Namen van functies en variabelen

    Taal: Engels
    Stijl: camelCase (eerste woord klein, elk volgend woord met een hoofdletter)
    Functies: Gebruik normale functies (geen arrow functions tenzij noodzakelijk)

2. Commentaar

    Plaatsing: Boven de betreffende code
    Stijl: Gebruik blokken met sterretjes om secties te onderscheiden

Voorbeeld:

// ******************
// Functie: Haalt gebruikersgegevens op
// ******************

function getUserData(userId) {
    // Code hier
}

3. Puntkomma's

    Regel: Ja, altijd puntkomma's gebruiken
    Reden: Voorkomt mogelijke problemen met automatische semicolon insertion (ASI) in JavaScript

Voorbeeld:

let age = 25;
console.log(age);

4. GitHub Management

    Github Manager: Arron

5. Branch Management

    Regel: Elk teamlid werkt in een aparte branch

Deze code regels helpen ons samen op 1 pagina blijven waar we gemakkelijker onze code ook kunnen begrijpen wanneer iemand anders er naar moet kijken.

## taak verdeling
Na dat we alles hadden besproken, en het grote plaatje aanwezig was van ons idee, hebben we een taak verdeling gemaakt. Arron en Peter gingen aan de back-end, Wieke en Yu'an Gingen aan de front-end. Elke maandag maakte we een taak verdeling, dat zag er ongeveer zo uit. We zitten in een groep en we benoemen alles dat er gedaan moet worden. Vervolgens noemen we het op en steekt een persoon zijn hand op die die taak interresant zou vinden om te doen. Zo zag een **lijst er uit:**
Wat er nog gedaan moet worden:
* Achtergronden moet aangepast worden (naar die transparate versie)
* Loading screen moet gekoppeld worden zodat het echt wordt laten zien wanner iets laad
* Navigatie moeten allemaal een route krijgen
* log out knop moet werken
* logo in navigatie
* swipen bij recomandaties

## Conseptualizering

### Gebruikers belangen
Ons platform helpt gebruikers bij het ontdekken van nieuwe podcasts die perfect aansluiten bij hun interesses. We zorgen ervoor dat luisteren naar podcasts moeiteloos en gepersonaliseerd wordt.

* Nieuwe podcasts ontdekken – Gebruikers krijgen toegang tot een breed scala aan podcasts, van populaire shows tot verborgen pareltjes die aansluiten bij hun voorkeuren.

* Aanbevelingen op basis van interesses – Door een slimme matchingtechnologie krijgen gebruikers gepersonaliseerde suggesties, zodat ze altijd content vinden die hen aanspreekt.

* Direct luisteren via Spotify – Met één klik kunnen podcasts eenvoudig worden geopend en afgespeeld via Spotify, zonder gedoe.

* Podcasts opslaan en beheren – Gebruikers kunnen hun favoriete podcasts opslaan, zodat ze deze later gemakkelijk kunnen terugvinden en beluisteren.

Zo maken we het ontdekken van de perfecte podcast leuker, sneller en persoonlijker!

### Flowchart
![image](https://github.com/user-attachments/assets/88cdd796-e80d-4c0e-8144-fcaa0d766568)
Deze flowchart geeft een overzicht van de gebruikersstroom binnen Podcast Match, een platform dat gebruikers helpt de perfecte podcast te vinden op basis van hun interesses. Hieronder volgt een gedetailleerde beschrijving van de verschillende fasen en functionaliteiten.

De gebruiker komt binnen op de landing page, waar de keuze wordt geboden om in te loggen of een nieuw account aan te maken. Dit is het startpunt van de applicatie.

**Login:** Gebruikers die al een account hebben, kunnen inloggen om toegang te krijgen tot hun gepersonaliseerde aanbevelingen.

**Register:** Nieuwe gebruikers kunnen een account aanmaken om gebruik te maken van de matching-functionaliteit.

Na het inloggen krijgt de gebruiker toegang tot de kernfunctionaliteiten van de applicatie. Dit zijn:

**Survey (Quiz):** Een vragenlijst die de interesses van de gebruiker in kaart brengt en de matching-algoritmes activeert.

**Favorieten:** Een overzicht van podcasts die de gebruiker als favoriet heeft gemarkeerd.

**Aanbevelingen:** Op basis van de quizresultaten en gebruikersvoorkeuren worden gepersonaliseerde podcast-aanbevelingen getoond.



De gebruiker heeft binnen het account-menu toegang tot verschillende instellingen en opties om de ervaring te personaliseren:

**Wachtwoord veranderen:** Gebruikers kunnen hun wachtwoord wijzigen voor extra veiligheid.

**Mijn favorieten:** Hier kunnen gebruikers hun opgeslagen podcasts bekijken en beheren.

**Doe de quiz opnieuw:** Indien de gebruiker andere podcasts wil ontdekken, kan de quiz opnieuw worden uitgevoerd.

**Log uit:** De gebruiker kan op elk moment uitloggen en terugkeren naar de landing page.



De applicatie leidt gebruikers van een eenvoudige startpagina naar een gepersonaliseerde omgeving waarin ze gemakkelijk podcasts kunnen ontdekken en beheren. De combinatie van een survey, favorieten en aanbevelingen zorgt ervoor dat de gebruiker continu relevante content ontvangt en de applicatie op een natuurlijke manier kan verkennen.

### Wireframe
Voor onze wireframe hebben de front-end developers snel een eerste opzet in Figma gemaakt. Dit gaf de back-end developers de mogelijkheid om feedback te geven op het ontwerp en de technische haalbaarheid. Ze konden aangeven hoe zij verwachten dat de integratie met de back-end zal verlopen, welke uitdagingen er mogelijk zijn en of bepaalde onderdelen efficiënter kunnen worden opgebouwd.

Daarnaast hebben we peerfeedback ontvangen op verschillende aspecten, zoals:

User Flow – Is de navigatie logisch en intuïtief voor de gebruiker? Zijn er verbeteringen mogelijk in de manier waarop gebruikers door de applicatie bewegen?

User Experience (UX) – Voelt de interface prettig en gebruiksvriendelijk aan? Zijn er obstakels die de gebruikerservaring kunnen verstoren?

User Interface (UI) – Ziet het ontwerp er visueel aantrekkelijk en consistent uit? Zijn er elementen die verbeterd kunnen worden om de interface helderder of efficiënter te maken?

Door deze feedback te verzamelen, kunnen we het ontwerp verder optimaliseren en zorgen voor een soepele samenwerking tussen front-end en back-end!
<img width="1156" alt="lofi-wireframes" src="https://github.com/user-attachments/assets/b714176f-26be-474f-8b9b-410bf1a3d6f6" />
![image](https://github.com/user-attachments/assets/2754103c-1b74-4fe9-8b76-5e3308d7b8a3)


### Stylegids
Onze stylegids bevat essentiële informatie die belangrijk is voor een consistente en herkenbare visuele identiteit. Hierin vind je richtlijnen over:

* Typografie – De gebruikte fonts, hun grootte en stijl om een samenhangende uitstraling te waarborgen.

* Kleurgebruik – De primaire, secundaire en accentkleuren die bijdragen aan een sterke merkbeleving.

* Illustratiestijl – De visuele stijl van illustraties om een uniforme look & feel te behouden.

* Designrichtlijnen – Belangrijke ontwerpelementen en lay-outprincipes voor een consistente gebruikerservaring.

* Logo-varianten – De verschillende versies van ons logo en hoe deze correct toegepast moeten worden.

Deze stylegids is handig voor iedereen die geïnteresseerd is in onze visuele stijl of een huisstijlanalyse wil uitvoeren. Het zorgt ervoor dat ons merk op alle platforms en uitingen herkenbaar en professioneel blijft!
![image](https://github.com/user-attachments/assets/c0008dc1-fe25-4bfa-b51e-9f1ea2bb0f96)


### Schetsen
Voor het logo hebben we eerst een aantal schetsen gemaakt om verschillende concepten te verkennen. Daarnaast hebben we ook schetsen gemaakt voordat we begonnen met de wireframes. Dit hielp ons om een duidelijke basis en richtlijn te hebben tijdens zowel het ontwerpen van de wireframes als tijdens het coderen.

Door vooraf schetsen te maken, voorkomen we dat we zonder richting in Figma gaan ontwerpen. Dit proces helpt ons om gestructureerd en doelgericht te werken, zodat het eindresultaat beter aansluit bij onze visie en gebruiksvriendelijkheid.
![WhatsApp Image 2025-03-26 at 09 35 03](https://github.com/user-attachments/assets/39c4215c-4c87-4d65-a688-f0ee3f3977e3)


### Jobstories
* Wanneer ik naar een podcast wil luisteren, wil ik gepersonaliseerde suggesties ontvangen, zodat ik eenvoudig nieuwe en interessante podcasts kan ontdekken.

* Wanneer ik op zoek ben naar nieuwe podcasts, wil ik kunnen filteren en zoeken op basis van mijn interesses, zodat ik snel een podcast vind die bij mij past.

* Wanneer ik een interessante podcast heb gevonden, wil ik deze kunnen opslaan in mijn favorieten, zodat ik hem later gemakkelijk terug kan vinden.

* Wanneer ik een nieuwe podcast heb gevonden, wil ik deze direct kunnen openen in Spotify, zodat ik zonder gedoe meteen kan luisteren.

Deze functies maken het ontdekken, opslaan en luisteren van podcasts eenvoudig en gebruiksvriendelijk!

### Onderzoek naar doelgroep
Onze doelgroep bestaat uit mensen die graag naar podcasts willen luisteren, maar niet precies weten welke podcasts bij hen passen. Ze zijn op zoek naar aanbevelingen die aansluiten bij hun interesses en hobby’s, zodat ze moeiteloos nieuwe content kunnen ontdekken.

Om deze gebruikers te helpen, matchen we hen met relevante podcasts op basis van hun voorkeuren. Door een gepersonaliseerde aanbevelingstool zorgen we ervoor dat elke gebruiker een podcast vindt die echt bij hem of haar past. Dit maakt het ontdekken van nieuwe podcasts leuker, gemakkelijker en afgestemd op ieders unieke smaak!

Onze doelgroep zijn dus mensen die naar podcasts willen luisteren maar niet weten waar ze moeten beginnen, of al zo veel podcast hebben geluisterd en niet meer weten wat ze moeten. Onze site helpt mensen meer podcasts te ontdekken.

## Github strategie
Onze GitHub-strategie bestond uit het werken met individuele branches per persoon, in plaats van branches op basis van functie. Dit hebben we gedaan omdat de taken al duidelijk waren verdeeld tussen de back-end en front-end teams.

Door iedereen een eigen branch te geven, konden we efficiënter werken zonder elkaar in de weg te zitten. Dit zorgde voor meer overzicht, minder conflicten bij het mergen en een gestroomlijnde workflow. Uiteindelijk werd alles samengevoegd in de main branch na grondige code reviews en testen.

## Prototying evalueren
Om onze prototypes te verbeteren, hebben we peerfeedback gevraagd en ontvangen, zowel binnen als buiten ons team. Dit hielp ons om kritisch te kijken naar de gebruiksvriendelijkheid en functionaliteit van onze applicatie.

We hebben grondig geanalyseerd wat handig is voor de gebruiker en hoe de flow van de applicatie verbeterd kan worden. Hierbij hebben we specifiek gekeken naar:

* De gebruikerservaring – Hoe intuïtief en efficiënt is de navigatie?

* Het aantal stappen in de quiz – Zijn er te veel of te weinig stappen, en wat is de meest gebruiksvriendelijke opzet?

* De huisstijl en vormgeving – Sluit het design aan bij onze branding en zorgt het voor een prettige visuele ervaring?

Dankzij deze feedback konden we gerichte aanpassingen maken en ons prototype verder optimaliseren! 

## Database ontwerp

Onze database is eigenlijk vrij simpel. We hebben ervoor gekozen om één schema aan te maken voor de gebruikers (`users`). Dit schema ziet er als volgt uit:

```js
const userSchema = new mongoose.Schema({
  username: String,
  email: String,
  password: String,
  favoritePodcasts: [
    {
      title: String,
      description: String,
      tags: [String],
      spotify_url: String,
      image: String,
    },
  ],
});
```

Dit schema zorgt ervoor dat gebruikers een account kunnen aanmaken en dat deze wordt opgeslagen in de database met de volgende gegevens:

- **Username**
- **Email**
- **Password**

Wanneer een gebruiker een podcast vindt en deze opslaat als favoriet, wordt dit toegevoegd aan het `favoritePodcasts`-veld binnen het `User`-model. Elke favoriete podcast bevat de volgende attributen:

- **Title**
- **Description**
- **Tags** (categorieën)
- **Spotify URL** (de link naar de podcast)
- **Image** (coverfoto van de podcast)

Met dit model kunnen we alle benodigde informatie ophalen uit de database.






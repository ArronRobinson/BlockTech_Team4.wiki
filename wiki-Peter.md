# Peter's WIKI

## Orienteren & Begrijpen

Zelf heb ik niet ontzettend veel binnen deze competentie gewerkt. Mijn andere teamleden hebben deze taak op zich genomen.

## Verbeelden en conceptualiseren

Samen met het team hebben we gebrainstormd over wat voor website we konden coderen met als voorwaarde dat dit ook enigszins haalbaar is. Na veel verschillende ideeën op een rijtje te hebben gezet zijn we op het idee gekomen om een podcast match website te bouwen. Het oorspronkelijke idee was gericht op het gebruik van een podcast API, echter waren er bij de meeste podcast API kosten aan verbonden. Hierdoor moesten we op andere oplossing komen.

Door deze limitatie zijn we op het idee gekomen om AI te gebruiken om podcast aanbevelingen te creëren (op basis van gebruiker data) en deze aanbevelingen vervolgens door te sturen naar Spotify om zo de daadwerkelijke podcast op te halen.

Het idee was leuk genoeg om hiervoor te gaan, maar of het überhaupt mogelijk was om aan de praat te krijgen wisten we nog niet zeker. Daarom ben ik gaan experimenteren met de Spotify en ChatGPT API's om te testen of ons idee mogelijk was. Na veel trail en error, is het uiteindelijke gelukt om een simpel prototype werkend te krijgen.

De gebruiker kan nu in een simpele UI wat voorkeuren invoeren en op basis daarvan een podcast aanbeveling laten genereren. Vervolgens krijg je een uitleg waarom deze podcast word aangeraden en waarom het echt iets voor jou is + de podcast player en image van spotify zodat je de podcast meteen kan luisteren om te checken of het wat voor jou is.

Het concept kan dus echt tot leven worden gebracht en het idee is nu om dit nu dieper uit te werken.

## Prototypen en uitwerken

#### Recommandaties genereren

Nadat het concept voor de website was opgezet en we een "proof-of-concept" hadden, hebben we onszelf groenlicht gegeven om het daadwerkelijke prototype te gaan bouwen. Ten eerste zijn hebben we een duidelijke taakverdeling gemaakt voor wie zich meer op de frontend ging focussen en wie op de backend, vervolgens hebben we ditzelfde gedaan voor de verdeling van de pagina's en functionaliteiten. We hebben daarmee ons best gedaan allemaal aan aparte onderdelen te werken, zodat we niet te veel dubbel werk deden en / of conflicten lieten ontstaan. 

Zelf heb ik mij voornamelijk gefocust op de backend, en specifiek gezegd op de functionaliteit van het genereren van de aanbevelingen. Een korte uitleg van wat mijn backend code in het prototype doet: Wanneer een gebruiker de survey heeft afgerond, worden alle gegeven antwoorden dynamisch in een text prompt geladen, deze tekst prompt bestaat uit allerlei aanwijzing voor ChatGPT om op een specifieke manier te reageren op de prompt. De prompt is als volgt:  

```javascript
function generatePodcastPrompt(userData, triedPodcasts, alreadyRecommendedPodcasts = []) {
  // Combine both sets of podcasts to exclude
  const allExcludedPodcasts = new Set([
    ...Array.from(triedPodcasts),
    ...alreadyRecommendedPodcasts,
  ]);
  const allowedTags = [
    "Sports",
    "Boeken",
    "Koken",
    "Gamen",
    "Muziek",
    "Film",
    "Nieuws en politiek",
    "Kunst",
    "Misdaad",
    "Geschiedenis",
    "Mode",
    "Lifestyle",
  ];

  return `A user is looking for a podcast recommendation.
    Their interests are: **${userData.interests.join(", ")}**.
    They prefer **${userData.preferred_podcast_length}** episodes.
    The podcast should have a **${userData.mood.join(", ")}** vibe.
    
    **Important Requirements**:
    - Recommend only **well-known, popular podcasts that are available on Spotify**.
    - Avoid niche recommendations that may not be widely available.
    - ONLY use these specific tags in the response: ${allowedTags.join(", ")}
    - Select 1-3 tags that best match the podcast from the allowed tags list.
    - Do not invent new tags or categories.
    
    **DO NOT RECOMMEND** these podcasts: ${Array.from(allExcludedPodcasts).join(
      ", "
    )}.
    
    **Return structured JSON in this format (without markdown):**
    {
        "title": "Podcast Name",
        "description": "A short explanation of why this podcast is recommended.",
        "tags": ["tag1", "tag2"],
        "spotify_search_query": "Podcast Name"
    };`;
}
```

De prompt is zo ontworpen dat we altijd een specifiek geformatteerde JSON respons ontvangen, die we vervolgens kunnen parsen en voor verschillende doeleinden kunnen gebruiken. Uit de ontvangen JSON kunnen we bijvoorbeeld de titel van de podcast naar spotify's API sturen om zo de daadwerkelijk podcast op te halen en deze ook afspeelbaar te maken. Verder kunnen we de andere data uit de JSON gebruiken om de gebruiker te voorzien van waardevolle informatie. Zoals waarom deze podcast interessant voor hun is en welke tags behoren aan deze podcast. 

#### De carousel

Vervolgens heb ik gewerkt aan het visueel maken van deze API requests. Hoe kunnen we chatGPT data en Spotify data op een leuke manier tonen aan de gebruiker. Hiervoor hebben we de result.ejs view opgezet. Op deze pagina wordt dynamisch de data opgehaald wanneer deze beschikbaar is, wanneer de survey nog niet is ingevuld wordt de gebruiker begroet met een pagina die vraagt of de gebruiker deze eerst wil invullen. 

De resultaten worden geladen in een div die is omgetoverd tot carousel. Binnen in deze div zit een `<ul>` met daarin dynamische `'<li>'s`. Wanneer er een podcast wordt gegenereerd, wordt de data dynamisch in de `<li>` geladen en krijgt deze ook meteen een index en "active" class meegegeven. Wanneer er nu nog een podcast wordt gegenereerd, wordt de active class weggehaald van de voorgaande podcast en wordt deze toegevoegd aan de nieuwe podcast. De active class zorgt ervoor de de list items een opacity krijgen van 1. Hierdoor ontstaat de illusie van een carousel. Terwijl eigenlijk alle list items boven elkaar zijn geplaatst, echter is er steeds maar 1 tegelijk visueel zichtbaar. 

Nog een uitdaging was het navigeren tussen resultaten pagina en de favoriete pagina. Het probleem was namelijk dat wanneer je de resultaten pagina verliet, de gegenereerde podcast ook verdwenen. De broer sloeg het wel enigszins op, echter kreeg je je resultaten alleen terug wanneer je via de "previous page" button van de browser gebruikte (al werkte dit ook alleen wanneer de browser nog niet ververst was). Dat werkt natuurlijk niet fijn als je even tussen deze twee pagina's wil navigeren. Er moest dus een manier komen hoe de resultaten werden opgeslagen in de browser, zodat we deze gewoon weer konden terugvinden zoals we deze hadden achtergelaten. Dit hebben we uit eindelijk mogelijk gemaakt doormiddel van express-session.

_**snippet uit de carousel.ejs**_

```
 <div class="recommendation-container">
            <div id="recommendations-carousel">
                <div class="recommendation-slide active" data-index="0">
                    <% if (podcast && spotify) { %>
                        <section class="podcast-header">
                            <div>
                                <p><span class="recommendation-label">We recommend</span></p>
                                <h2><%= podcast.title %></h2>
                                <p class="spotify-description">
                                    <span class="truncated-description"><%= spotify.description %></span>
                                </p>
                            </div>
                            <div>
                                <section class="podcast-image-container" data-name="<%= podcast.title %>">
                                    <% if (spotify.image) { %>
                                        <img src="<%= spotify.image %>" alt="<%= podcast.title %>" class="podcast-image">
                                    <% } else { %>
                                        <img src="/images/podcast-placeholder.jpg" alt="Podcast Placeholder Image" class="podcast-image">
                                    <% } %>
                                </section>
                            </div>
                        </section>
                    

                        <section class="explanation">
                            <h3>Why you might like it</h3>
                            <p><%= podcast.explanation || "Based on your interests and preferences, we think you'll enjoy this podcast. It matches your taste in content and listening style." %></p>
                        </section>

                        <div class="podcast-tags">
                            <% if (podcast.tags && podcast.tags.length > 0) { %>
                                <h4>Tags:</h4>
                                <ul class="tag-list">
                                    <% podcast.tags.forEach(tag => { %>
                                        <li class="tag"><%= tag %></li>
                                    <% }) %>
                                </ul>
                            <% } %>
                        </div>

                        <section class="spotify-section">
                            <h3>Listen on Spotify</h3>
                            <% if (spotify.embed_url) { %>
                                <div class="spotify-player">
                                    <iframe 
                                        src="<%= spotify.embed_url %>" 
                                        width="100%" 
                                        height="232" 
                                        frameborder="0" 
                                        allowtransparency="true" 
                                        allow="encrypted-media">
                                    </iframe>
                                </div>
                            <% } else if (spotify.spotify_url) { %>
                                <a href="<%= spotify.spotify_url %>" target="_blank" class="spotify-link">
                                    <img src="/images/spotify-logo.png" alt="Spotify Logo" class="spotify-logo">
                                    Open in Spotify
                                </a>
                            <% } %>
                        </section>
                        
                        
                    <% } else { %>
                        <section class="no-results">
                            <h2>Sorry, we couldn't find a matching podcast</h2>
                            <p>Please try again with different preferences or categories.</p>
                            <a href="/survey" class="action-button">Back to Survey</a>
                        </section>
                    <% } %>
                </div>
            </div>
        </div>
```


_**snippet uit de carousel.js**_

```
function updateCarouselDisplay() {
        // Update indicator
        currentIndexEl.textContent = currentIndex + 1;
        
        // Update slides
        const slides = carousel.querySelectorAll('.recommendation-slide');
        slides.forEach((slide, i) => {
            if (i === currentIndex) {
                slide.classList.add('active');
            } else {
                slide.classList.remove('active');
            }
        });
        

        // Call the function that handles button states
        updateCarouselControls();
        
        // Save current carousel state to the session
        saveCarouselToSession();
    }
    
    // Update carousel controls visibility and state
    function updateCarouselControls() {
        totalCountEl.textContent = recommendations.length;
        currentIndexEl.textContent = currentIndex + 1;
        
        prevBtn.disabled = currentIndex === 0;
        nextBtn.disabled = currentIndex === recommendations.length - 1 || recommendations.length <= 1;
    }
    
    // Save the current carousel data to the session
    function saveCarouselToSession() {
        // Create a simplified version of recommendations for the session
        const sessionData = recommendations.map(podcast => ({
            title: podcast.title,
            description: podcast.description,
            explanation: podcast.explanation,
            tags: podcast.tags,
            spotify_url: podcast.spotify_url,
            embed_url: podcast.embed_url,
            image: podcast.image,
            available: true
        }));
        
        // Send to server to store in session
        fetch('/api/save-carousel', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({ podcasts: sessionData })
        })
        .catch(error => {
            console.error('Error saving carousel to session:', error);
        });
    }
```

## Evalueren

#### Gebruikers belangen

Om te beginnen is het belangrijk om te kijken of de absolute kernvoorwaarde van de applicatie zijn geïmplementeerd. Dit zijn: 
1. Nieuwe podcasts ontdekken – Gebruikers krijgen toegang tot een breed scala aan podcasts, van populaire shows tot verborgen pareltjes die aansluiten bij hun voorkeuren.

2. Aanbevelingen op basis van interesses – Door een slimme matchingtechnologie krijgen gebruikers gepersonaliseerde suggesties, zodat ze altijd content vinden die hen aanspreekt.

3. Direct luisteren via Spotify – Met één klik kunnen podcasts eenvoudig worden geopend en afgespeeld via Spotify, zonder gedoe.

4. Podcasts opslaan en beheren – Gebruikers kunnen hun favoriete podcasts opslaan, zodat ze deze later gemakkelijk kunnen terugvinden en beluisteren.

Vrijwel alle kernvoorwaarde zijn terug te vinden in het eindproduct, echter ontbreekt er 1 klein detail, namelijk: Dat de gebruiker wel zijn / haar favoriete podcast kan terugvinden en beheren, alleen deze niet direct weer kan beluisteren. De gebruiker kan de favoriete nu slechts gebruiken als een geheugensteuntje om zelf de podcast weer mee op te zoeken. Dit is dan ook 1 van de functionaliteiten die zeker nog geïmplementeerd zou worden als we meer tijd hadden gehad om de website compleet uit te bouwen. Verder mis ik naar eigen zeggen ook nog een duidelijk homepage, waar echt even goed beschreven staat wat de website de gebruiker te bieden heeft. Op dit moment moet je maar gewoon op blindt vertrouwen de tool op de website gebruiken zonder dat je een goede verwachting hebt wat er eigenlijk op je af zal komen en wat je van de site kunt verwachten. Deze UX zou ik dan persoonlijk ook nog graag willen uitbreiden. 

#### Security check

In website development is het beveiligen van je website ontzettend belangrijk. Doe je dit niet of in te lage mate dan loopt de website een verhoogd risico om gehackt te worden door kwaadwillende mensen die data willen stelen, je site offline willen halen of andere kwade bedoelingen hebben. Aangezien onze website gebruik maakt van een user database met daarin gevoelige informatie, zoals wachtwoorden en email adressen is het van groot belang dat deze data zo goed mogelijk beveiligd is. Een van de manier waarmee we deze informatie beschermen is door de wachtwoorden ge-hashed op te slaan, wat inhoudt dat het wachtwoord niet 1 op 1 staat opgeslagen in de database, maar is verstopt in een cryptische code, die lastig te ontcijferen is voor kwaadwillende. Hierdoor kunnen hackers die toegang krijgen tot de database nog steeds niet zomaar toegang krijgen tot de accounts van gebruikers. 

Verder zetten we ook een sessie limiet in voor hoe lang de gebruiker ingelogd kan blijven per sessie, wanneer de sessie is verlopen, moet de gebruiker opnieuw inloggen om toegang te krijgen tot de website. Op deze manier beveilig je de gebruiker in het geval dat ze de site per ongeluk open laten staan op een publieke computer. Nu kan iemand die later toegang heeft tot de computer niet zomaar je account gebruiken of aanpassingen maken. 

Ook zijn er een aantal beveiligingsmaatregelen die zeker nog verbeterd kunnen worden om de site echt veilig te maken. Na onze complete code gedeeld te hebben met chatGPT met de vraag waar de voornaamste risico liggen, kwamen de volgende veiligheidsmaatregelen die nog missen:

##### CSRF Protection
	
Om "Cross-Site Request Forgery" te voorkomen. Een principe waar kwaadwillende sites ongezien schadelijke code in je systeem injecteren door zichtoor te doen als de gebruiker.

##### Input validation
	
Dit is nodig om te voorkomen dat hackers code kunnen injecteren door het invullen van forms op de website. Zo kunnen hackers bijvoorbeeld code toevoegen aan onze input velden van de form via de devtools, en deze vervolgens submitten. Door deze input velden voor het opsturen eerst door een code "opschoner" te halen die regels toepast zoals alleen de `<p>` tag is hier toegestaan, kunnen er geen script of andere code toegevoegd worden aan de site. Dit is dan ook nog een belangrijke maatregel om toe te voegen aan onze site voordat deze live zou kunnen. 

##### Rate Limiting ChatGPT

Op dit moment is er geen rate limit naar chatGPT toe, dus kan een gebruiker eindeloos opnieuw en opnieuw requests sturen. Dit kost niet alleen geldt en energie, maar ook de snelheid van de server voor andere gebruikers. Het is dus van belang dat dit op een goede manier wordt ingebouwd. Zo kunnen we het aantal request per minuut limiteren, de snelheid waarmee je weer een nieuwe podcast kan genereren en tot slot een login vereisen om de chatGPT api te kunnen gebruiken.

## Samen ontwerpen

Dit was misschien wel het lastigste van het gehele project. Niet omdat mijn teamleden het werk niet goed deden (juist in tegendeel), maar omdat we allemaal zo veel code apart van elkaar aan het schrijven waren en soms het overzicht verloren wie waaraan werkte, ging er veel mis bij het samenvoegen van de code. Hierdoor hebben we vele uren aan bugfixing moeten doen om deze problemen op te lossen. Ik heb dan ook tijdens dit project geleerd dat het in development extreem belangrijk is om zowel een goede en flexibel development plan op te zetten, met daarin veel focus op de taakverdeling en codeer afspraken. Alleen als je dit goed doet, kun je als team snel en gemakkelijk bewegen. Dit is, naar wat ik nu heb ervaren, absoluut niet makkelijk en vraagt om veel trail en error. Als beginnend developer weet ik nog niet goed wat goede standaarden zijn en waar op te letten tijdens het maken van deze afspraken. 

Verder heb ik mijn best gedaan zo goed mogelijk naar het team te communiceren waar ik zelf mee bezig, zodat niemand dubbel werk aan het doen is. Soms was het echter wel lastig om hulp te vragen aan de andere omdat je zo gefocust bent op je eigen code, dat je er al snel vanuit gaat dat de andere teamleden toch niet jouw code begrijpen. Achteraf gezien had ik best vaker om hulp kunnen vragen of gewoon mijn vraag op een algemenere manier kunnen stellen. Bijvoorbeeld, ik kom niet uit probleem X, hoe lossen jullie dit soort problemen meestal op? In plaats van vragen naar een directe oplossingen. 

Al om al, ging de samenwerking binnen ons team erg goed en iedereen communiceerde actief naar elkaar, en altijd op een vriendelijke en respectvolle manier.
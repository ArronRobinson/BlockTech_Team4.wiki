# Peter's WIKI

## Orienteren & Begrijpen

## Verbeelden en conceptualiseren

Samen met het team hebben we gebrainstormd over wat voor website we konden coderen met als voorwaarde dat dit ook enigszins haalbaar is. Na veel verschillende ideeën op een rijtje te hebben gezet zijn we op het idee gekomen om een podcast match website te bouwen. Het oorspronkelijke idee was gericht op het gebruik van een podcast API, echter waren er bij de meeste podcast API kosten aan verbonden. Hierdoor moesten we op andere oplossing komen.

Door deze limitatie zijn we op het idee gekomen om AI te gebruiken om podcast aanbevelingen te creëren (op basis van gebruiker data) en deze aanbevelingen vervolgens door te sturen naar Spotify om zo de daadwerkelijke podcast op te halen.

Het idee was leuk genoeg om hiervoor te gaan, maar of het überhaupt mogelijk was om aan de praat te krijgen wisten we nog niet zeker. Daarom ben ik gaan experimenteren met de Spotify en ChatGPT API's om te testen of ons idee mogelijk was. Na veel trail en error, is het uiteindelijke gelukt om een simpel prototype werkend te krijgen.

De gebruiker kan nu in een simpele UI wat voorkeuren invoeren en op basis daarvan een podcast aanbeveling laten genereren. Vervolgens krijg je een uitleg waarom deze podcast word aangeraden en waarom het echt iets voor jou is + de podcast player en image van spotify zodat je de podcast meteen kan luisteren om te checken of het wat voor jou is.

Het concept kan dus echt tot leven worden gebracht en het idee is nu om dit nu dieper uit te werken.

## Prototypen en uitwerken

#### Recommandaties genereren

Nadat het concept voor de website was opgezet en we een “proof-of-concept” hadden, hebben we onszelf groenlicht gegeven om het daadwerkelijke prototype te gaan bouwen. Ten eerste zijn hebben we een duidelijke taakverdeling gemaakt voor wie zich meer op de frontend ging focussen en wie op de backend, vervolgens hebben we ditzelfde gedaan voor de verdeling van de pagina’s en functionaliteiten. We hebben daarmee ons best gedaan allemaal aan aparte onderdelen te werken, zodat we niet te veel dubbel werk deden en / of conflicten lieten ontstaan. 

Zelf heb ik mij voornamelijk gefocust op de backend, en specifiek gezegd op de functionaliteit van het genereren van de aanbevelingen. Een korte uitleg van wat mijn backend code in het prototype doet: Wanneer een gebruiker de survey heeft afgerond, worden alle gegeven antwoorden dynamisch in een text prompt geladen, deze tekst prompt bestaat uit allerlei aanwijzing voor ChatGPT om op een specifieke manier te reageren op de prompt. De prompt is als volgt:  

`
function generatePodcastPrompt(userData, triedPodcasts, alreadyRecommendedPodcasts = []) {
    // Combine both sets of podcasts to exclude
    const allExcludedPodcasts = new Set([...Array.from(triedPodcasts), ...alreadyRecommendedPodcasts]);
    
    
    const allowedTags = [
        'Sports', 'Boeken', 'Koken', 'Gamen', 'Muziek', 'Film', 
        'Nieuws en politiek', 'Kunst', 'Misdaad', 'Geschiedenis', 'Mode', 'Lifestyle'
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
    
    **DO NOT RECOMMEND** these podcasts: ${Array.from(allExcludedPodcasts).join(", ")}.
    
    **Return structured JSON in this format (without markdown):**
    {
        "title": "Podcast Name",
        "description": "A short explanation of why this podcast is recommended.",
        "tags": ["tag1", "tag2"],
        "spotify_search_query": "Podcast Name"
    }`;

De prompt is zo ontworpen dat we altijd een specifiek geformatteerde JSON respons ontvangen, die we vervolgens kunnen parsen en voor verschillende doeleinden kunnen gebruiken. Uit de ontvangen JSON kunnen we bijvoorbeeld de titel van de podcast naar spotify’s API sturen om zo de daadwerkelijk podcast op te halen en deze ook afspeelbaar te maken. Verder kunnen we de andere data uit de JSON gebruiken om de gebruiker te voorzien van waardevolle informatie. Zoals waarom deze podcast interessant voor hun is en welke tags behoren aan deze podcast. 

#### De carousel

Vervolgens heb ik gewerkt aan het visueel maken van deze API requests. Hoe kunnen we chatGPT data en Spotify data op een leuke manier tonen aan de gebruiker. Hiervoor hebben we de result.ejs view opgezet. Op deze pagina wordt dynamisch de data opgehaald wanneer deze beschikbaar is, wanneer de survey nog niet is ingevuld wordt de gebruiker begroet met een pagina die vraagt of de gebruiker deze eerst wil invullen. 

De resultaten worden geladen in een div die is omgetoverd tot carousel. Binnen in deze div zit een `<ul>` met daarin dynamische `'<li>’s`. Wanneer er een podcast wordt gegenereerd, wordt de data dynamisch in de `<li>` geladen en krijgt deze ook meteen een index en “active” class meegegeven. Wanneer er nu nog een podcast wordt gegenereerd, wordt de active class weggehaald van de voorgaande podcast en wordt deze toegevoegd aan de nieuwe podcast. De active class zorgt ervoor de de list items een opacity krijgen van 1. Hierdoor ontstaat de illusie van een carousel. Terwijl eigenlijk alle list items boven elkaar zijn geplaatst, echter is er steeds maar 1 tegelijk visueel zichtbaar. 


Nog een uitdaging was het navigeren tussen resultaten pagina en de favoriete pagina. Het probleem was namelijk dat wanneer je de resultaten pagina verliet, de gegenereerde podcast ook verdwenen. De broer sloeg het wel enigszins op, echter kreeg je je resultaten alleen terug wanneer je via de “previous page” button van de browser gebruikte (al werkte dit ook alleen wanneer de broer nog niet ververst was). Dat werkt natuurlijk niet fijn als je even tussen deze twee pagina’s wil navigeren. Er moest dus een manier komen hoe de resultaten werden opgeslagen in de browser, zodat we deze gewoon weer konden terugvinden zoals we deze hadden achtergelaten. Dit hebben we uit eindelijk mogelijk gemaakt doormiddel van express-session.

## Evalueren



## Samen ontwerpen



## Professioneel & Vakkundig Ontwerpen








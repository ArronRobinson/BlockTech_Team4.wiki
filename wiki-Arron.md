# Product biografie

## Oriënteren en begrijpen

Aan het begin van het project heb ik me gericht op het begrijpen en inrichten van de technische workflow waarbinnen we als team gingen werken. Ik zette de GitHub-repository op, maakte branches aan voor ieder teamlid, installeerde de benodigde dependencies en richtte ook de MongoDB-database in. Daarnaast zorgde ik ervoor dat iedereen wist hoe ze met Git konden werken, zodat we als team een makkelijke start konden maken. Dit hielp om helderheid te creëren over onze werkwijze en zorgde ervoor dat iedereen met vertrouwen aan het project kon werken.

Tijdens deze oriëntatiefase heb ik ook verschillende modules onderzocht om te bepalen welke het meest geschikt zouden zijn voor onze site. Voor authenticatie koos ik voor het gebruik van JWT (JSON Web Tokens) in plaats van traditionele sessies, omdat JWT beter aansluit bij moderne, schaalbare webapplicaties. JWT biedt een stateless manier van inloggen, waardoor er geen sessiegegevens op de server opgeslagen hoeven te worden. Dit maakt het systeem lichter en beter geschikt voor een frontend-backend structuur zoals wij die gebruikten. Bovendien kunnen tokens eenvoudig via headers worden meegestuurd, wat zorgt voor meer flexibiliteit bij het communiceren tussen client en server.

Voor het werken met onze database koos ik voor Mongoose in plaats van de standaard MongoDB driver. Mongoose biedt het voordeel van een duidelijke datastructuur via schema’s, waardoor het eenvoudig is om validatie toe te passen en fouten te voorkomen. Ook maakt Mongoose het mogelijk om met modellen te werken, wat zorgt voor overzichtelijke en onderhoudbare code.

Door actief te onderzoeken welke technologieën het beste pasten bij onze werkwijze en projectstructuur, kon ik weloverwogen keuzes maken die hebben bijgedragen aan een stabiele en goed georganiseerde omgeving.

## Conceptualiseren & verbeelden

Samen hebben we nagedacht over het concept van de website en hoe we het 'matchen' hierin wilden verwerken. Uiteindelijk kwamen we op het idee om een platform te ontwikkelen waarbij gebruikers op basis van een aantal voorkeuren hun perfecte podcast kunnen vinden.

Om dit mogelijk te maken, besloten we gebruik te maken van AI in combinatie met de Spotify API. De gebruiker selecteert enkele voorkeuren, die vervolgens via een prompt naar een AI-model worden gestuurd. De AI vindt een passende podcasttitel, die daarna naar de Spotify API wordt gestuurd. Deze stuurt vervolgens de bijbehorende podcast terug met beschrijving, coverfoto en een afspeelbare aflevering.

Om dit concept visueel vorm te geven, zijn we gezamenlijk gaan ontwerpen in Figma. Hierin werkten we een eerste basisontwerp uit en bepaalden we welke functionaliteiten op de site aanwezig moesten zijn, zoals inloggen, het toevoegen van favorieten en het instellen van voorkeuren voor het zoeken naar podcasts.

Tot slot bedachten we een passende naam voor het platform: MatchCast.



## Prototypen

### Database connectie

Binnen het team hebben we een duidelijke rolverdeling gemaakt, waarbij ik de taak als back-ender op mij nam. Ik ben direct aan de slag gegaan met het opzetten van de database in **MongoDB** en het leggen van een connectie via het `server.js`-bestand.

```javascript
const uri = `mongodb+srv://${process.env.DATA_USERNAME}:${process.env.DATA_PW}@${process.env.DATA_HOST}/${process.env.DATA_NAME}?retryWrites=true&w=majority`;
```

Met bovenstaande regel creëerde ik een variabele (`uri`) die alle gegevens bevat om verbinding te maken met de database. Uiteraard is alle gevoelige data beveiligd met behulp van het `.env`-bestand. Met een eenvoudige functie heb ik vervolgens de connectie gelegd:

```javascript
mongoose.connect(uri, {
    useNewUrlParser: true,
    useUnifiedTopology: true,
})
.then(() => console.log("Connected to MongoDB"))
.catch(err => console.error("Error connecting to MongoDB:", err));
```

Hierin gebruik ik `console.log()` om te controleren of de connectie is geslaagd of niet.

---

### Registratie

Nu wilden we de database natuurlijk vullen met data. De volgende stap was het bouwen van een registratiefunctie. Hiervoor heb ik in `server.js` eerst een schema aangemaakt met behulp van de **Mongoose**-module:

```javascript
const userSchema = new mongoose.Schema({
    username: String,
    email: String,
    password: String,
    favoritePodcasts: [{
        title: String,
        description: String,
        tags: [String],
        spotify_url: String,
        image: String
    }],
});
```

Zo'n schema beschrijft welke gegevens van de gebruiker worden opgeslagen en hoe ze gestructureerd zijn in MongoDB.

Voor het daadwerkelijk registreren van een gebruiker heb ik de volgende functie geschreven:

```javascript
app.post("/signup", async (req, res) => {
    const { username, email, password } = req.body;

    try {
        const existingUser = await User.findOne({ email });
        if (existingUser) {
            return res.status(400).json({ message: "User already exists" });
        }

        const hashedPassword = await bcrypt.hash(password, 10);

        const newUser = new User({ username, email, password: hashedPassword });
        await newUser.save();

        res.redirect("/login");
    } catch (error) {
        res.status(500).json({ message: "Error signing up" });
    }
});
```

Tijdens het uitvoeren van deze functie gebeuren er meerdere dingen:

* De ingevoerde gegevens (`username`, `email`, `password`) worden uit de request body gehaald.
* Er wordt gecontroleerd of er al een gebruiker bestaat met hetzelfde e-mailadres.
* Als dit zo is, krijgt de gebruiker het bericht: *"User already exists."*
* Vervolgens wordt het wachtwoord beveiligd met **bcrypt**, dat het wachtwoord versleutelt via een zogeheten hash.

```javascript
const hashedPassword = await bcrypt.hash(password, 10);
```

Deze hashing zorgt ervoor dat het wachtwoord onleesbaar is wanneer het wordt opgeslagen in de database. Dit is belangrijk voor de beveiliging, bijvoorbeeld in het geval dat een database gehackt wordt — de echte wachtwoorden zijn dan niet zichtbaar.

Als alles goed gaat, wordt de informatie opgeslagen in een `newUser`-object en wordt deze vervolgens opgeslagen in de database:

```javascript
const newUser = new User({ username, email, password: hashedPassword });
await newUser.save();
```
---

### Log in

Nadat de registratie succesvol was opgezet, ben ik verder gegaan met het bouwen van de **loginfunctionaliteit**. Hierbij heb ik ervoor gezorgd dat gebruikers op een veilige manier kunnen inloggen, hun sessie behouden via een **JWT-token**, en dat de login wordt beschermd tegen brute-force aanvallen met een **login limiter**.

De loginroute ziet er als volgt uit:

```javascript
app.post("/login", loginLimiter, async (req, res) => {
    const { username, password } = req.body;

    try {
        const user = await User.findOne({ username });
        if (!user) return res.status(400).json({ message: "User not found" });

        const isMatch = await bcrypt.compare(password, user.password);
        if (!isMatch) return res.status(400).json({ message: "Invalid credentials" });

        const token = jwt.sign(
            { userId: user._id, username: user.username },
            SECRET_KEY,
            { expiresIn: "7d" }
        );

        res.cookie("token", token, {
            httpOnly: true,
            secure: process.env.NODE_ENV === "production",
            maxAge: 120 * 60 * 1000,
            sameSite: "strict"
        });

        res.redirect("/survey");
    } catch (error) {
        res.status(500).json({ message: "Error logging in", error: error.message });
    }
});
```

---

### Wat gebeurt er?

1. **Gegevens ophalen:**
   De `username` en `password` worden uit de `req.body` gehaald, oftewel uit het formulier dat de gebruiker invult.

2. **Gebruiker zoeken:**
   Er wordt gecontroleerd of er een gebruiker bestaat met de opgegeven gebruikersnaam:

   ```javascript
   const user = await User.findOne({ username });
   ```

   Als de gebruiker niet bestaat, krijgt de gebruiker een foutmelding: `"User not found"`.

3. **Wachtwoord controleren:**
   Vervolgens wordt het ingevoerde wachtwoord vergeleken met het gehashte wachtwoord in de database:

   ```javascript
   const isMatch = await bcrypt.compare(password, user.password);
   ```

   Als het wachtwoord niet klopt, wordt een foutmelding teruggestuurd: `"Invalid credentials"`.

---

### JWT-token

Als de inloggegevens juist zijn, wordt er een **JWT-token** (JSON Web Token) gegenereerd:

```javascript
const token = jwt.sign(
    { userId: user._id, username: user.username },
    SECRET_KEY,
    { expiresIn: "7d" }
);
```

* Deze token bevat versleutelde gegevens over de gebruiker (zoals ID en gebruikersnaam).
* De token wordt beveiligd met een geheime sleutel (`SECRET_KEY`) en is 7 dagen geldig.
* De token wordt vervolgens opgeslagen als een cookie in de browser:

  ```javascript
  res.cookie("token", token, {
      httpOnly: true,
      secure: process.env.NODE_ENV === "production",
      maxAge: 120 * 60 * 1000,
      sameSite: "strict"
  });
  ```

**Waarom JWT gebruiken?**
Met een JWT-token hoeft de gebruiker niet bij elke actie opnieuw in te loggen. De server kan aan de hand van de token verifiëren wie de gebruiker is. Omdat de token in een `httpOnly`-cookie zit, is deze niet toegankelijk via JavaScript en dus beter beschermd tegen XSS-aanvallen.

---

### Login limiter (rate limiting)

Om brute-force aanvallen tegen te gaan (waarbij een persoon meerdere keren achter elkaar probeert in te loggen), heb ik een **login limiter** toegevoegd:

```javascript
const loginLimiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minuten
    max: 5, // maximaal 5 pogingen
    message: "Too many login attempts"
});
```

* Gebruikers mogen maximaal **5 keer proberen in te loggen binnen 15 minuten**.
* Als deze limiet wordt overschreden, krijgen ze de foutmelding: *"Too many login attempts"* en worden verdere verzoeken tijdelijk geblokkeerd.
* Dit helpt voorkomen dat bots of hackers eindeloos combinaties van gebruikersnamen en wachtwoorden uitproberen.

Met deze loginfunctionaliteit heb ik gezorgd voor:

* Veilige gebruikersauthenticatie via `bcrypt` en `JWT`.
* Session management via cookies.
* Extra beveiliging tegen misbruik via `rateLimit`.

Deze onderdelen vormen samen een solide basis voor een veilige backend waar gebruikersgegevens goed worden beschermd.

---

### Routebeveiliging en uitloggen

Nadat een gebruiker succesvol is ingelogd en een **JWT-token** heeft ontvangen, is het belangrijk dat deze token ook gebruikt wordt om bepaalde routes te **beveiligen**. Denk bijvoorbeeld aan een dashboard, profielpagina of instellingen: deze moeten niet toegankelijk zijn voor gebruikers die niet ingelogd zijn. Om dit te regelen heb ik een functie genaamd `authenticateToken` geschreven.

```javascript
function authenticateToken(req, res, next) {
    const token = req.cookies.token;
    if (!token) return res.status(401).json({ message: "Access Denied" });

    jwt.verify(token, SECRET_KEY, (err, user) => {
        if (err) return res.status(401).json({ message: "Invalid Token" });
        req.user = user;
        next();
    });
}
```

---

### Wat doet deze functie?

1. **Token ophalen:**
   De token wordt uit de cookies van de request gehaald:

   ```javascript
   const token = req.cookies.token;
   ```

   Als er geen token is, betekent dat dat de gebruiker niet is ingelogd, en wordt de toegang geweigerd met de foutmelding `"Access Denied"`.

2. **Token verifiëren:**
   Als er wel een token aanwezig is, wordt deze geverifieerd met de geheime sleutel:

   ```javascript
   jwt.verify(token, SECRET_KEY, (err, user) => {
       if (err) return res.status(401).json({ message: "Invalid Token" });
   });
   ```

   Bij een geldige token worden de gegevens toegevoegd aan `req.user`, zodat deze beschikbaar is in de rest van de route.

3. **Doorgaan naar de volgende stap:**
   Als alles klopt, wordt de functie `next()` aangeroepen en krijgt de gebruiker toegang tot de beschermde route.

---

### Waarom is dit belangrijk?

De `authenticateToken`-functie zorgt ervoor dat **alleen ingelogde gebruikers toegang hebben tot bepaalde routes**. Dit is essentieel voor:

* Het beschermen van gevoelige gebruikersdata (zoals profielinstellingen of accountinformatie).
* Het voorkomen dat niet-ingelogde gebruikers acties kunnen uitvoeren zoals content posten, stemmen of iets bestellen.

Door deze middleware toe te passen op routes, kun je eenvoudig controleren of iemand wel bevoegd is om die route te bezoeken:

```javascript
app
    .get('/', onindex)
    .get('/signup', onsignup)
    .get('/login', onlogin)
    .get('/favorite', authenticateToken, onfavorite)
    .get('/survey', authenticateToken, onsurvey)
    .get('/recommend', authenticateToken, surveyCompletedCheck, onresult)
    .get('/account', authenticateToken, onaccount)
    .get('/wachtwoordveranderen', authenticateToken, onwwveranderen)
```

Hier is te zien dat bij het bezoeken van bepaalde routes, de 'authenticateToken' functie word geroepen. Als iemand niet is ingelogd (en dus geen geldige token heeft), krijgt die persoon automatisch geen toegang.

---

### Uitloggen

Uiteraard is het ook belangrijk dat een gebruiker **veilig kan uitloggen**. Hiervoor heb ik de volgende eenvoudige `logout`-route gemaakt:

```javascript
app.post("/logout", (req, res) => {
    res.cookie("token", "", { maxAge: 0 });
    res.redirect("/login");
});
```

* De `token`-cookie wordt hierbij **leeg gemaakt** en de levensduur wordt op 0 gezet, waardoor de browser de token direct verwijdert.
* Na het uitloggen wordt de gebruiker automatisch doorgestuurd naar de loginpagina.

Zonder deze stap blijft de token aanwezig in de browser, waardoor iemand in theorie opnieuw toegang kan krijgen zolang de token geldig is. Door de cookie bewust te verwijderen, wordt de sessie beëindigd en zijn beveiligde routes niet meer toegankelijk zonder opnieuw in te loggen.

---

### Favorieten toevoegen en verwijderen

Een belangrijk onderdeel van onze applicatie is dat gebruikers hun favoriete podcasts kunnen beheren. Hiervoor zijn er twee routes opgezet: één om een podcast toe te voegen aan de favorietenlijst en één om een podcast te verwijderen. Beide routes zijn beveiligd met authenticateToken, zodat alleen ingelogde gebruikers toegang hebben.

### Toevoegen

Deze route laat een gebruiker toe om een podcast op te slaan als favoriet:


```javascript
app.post("/add-favorite", authenticateToken, async (req, res) => {
    try {
        const { title, description, tags, spotify_url, image } = req.body;

        if (!title || !spotify_url) {
            return res.status(400).json({ success: false, message: "Invalid podcast data" });
        }

        const user = await User.findById(req.user.userId);
        if (!user) {
            return res.status(401).json({ success: false, message: "User not found" });
        }

        const alreadyExists = user.favoritePodcasts.some(podcast => 
            podcast.title.toLowerCase() === title.toLowerCase()
        );
        
        if (alreadyExists) {
            return res.status(200).json({ 
                success: true, 
                isFavorite: true, 
                message: "Podcast already in favorites" 
            });
        }

        user.favoritePodcasts.push({ title, description, tags, spotify_url, image });
        await user.save();

        res.status(200).json({ 
            success: true, 
            isFavorite: true,
            message: "Podcast added to favorites" 
        });
    } catch (error) {
        res.status(500).json({ success: false, message: "Error adding favorite" });
    }
});
```

### Uitleg

* De route is beveiligd met `authenticateToken`, zodat alleen ingelogde gebruikers toegang hebben.

* Input wordt gevalideerd op aanwezigheid van title en spotify_url.

* Er wordt gecontroleerd of de podcast al in de favorieten staat.

Als de podcast nog niet bestaat, wordt deze toegevoegd aan het `favoritePodcasts`-veld in de database.

### Verwijderen

Deze route verwijdert een podcast uit de favorietenlijst:

```javascript
app.post("/remove-favorite", authenticateToken, async (req, res) => {
    try {
        const { podcastTitle } = req.body;
        
        await User.findByIdAndUpdate(req.user.userId, {
            $pull: { favoritePodcasts: { title: podcastTitle } }
        });
        
        res.status(200).json({ success: true });
    } catch (error) {
        res.status(500).json({ success: false, message: "Error removing favorite" });
    }
});
```

### Uitleg

* Ook hier wordt `authenticateToken` gebruikt om alleen ingelogde gebruikers toegang te geven.

* Met `$pull` van MongoDB wordt de podcast uit het array `favoritePodcasts` gehaald op basis van de titel.

---


## Evalueren

Zeker! Hier is een verbeterde versie van het kopje **Evalueren**, met jouw input over het implementeren van gebruikersbelangen en jouw werk aan de beveiliging:

---

### Evalueren

Aan het einde van het project kijk ik positief terug op het proces en onze samenwerking als team. We hebben een functionerend en gebruiksvriendelijk eindproduct opgeleverd waarin de belangen van de gebruiker goed zijn meegenomen. Denk hierbij aan een toegankelijke interface, duidelijke feedback op interacties en functies die echt aansluiten op de behoeften van de doelgroep.

Wat goed ging, was dat we duidelijke afspraken maakten en elkaar actief hielpen bij problemen. Ook de communicatie verliep soepel, we wisten vrijwel altijd waar iedereen mee bezig was, en we gaven regelmatig feedback op elkaars werk.

Ik heb me tijdens het project vooral gericht op het backendgedeelte van de site. Daarbij heb ik me veel beziggehouden met de beveiliging van de applicatie. Denk aan het implementeren van authenticatie met JWT, het beveiligen van routes, het voorkomen van brute force attacks via rate limiting, en het veilig opslaan van wachtwoorden met bcrypt. Hierdoor is de site niet alleen gebruiksvriendelijk, maar ook veilig in gebruik. Iets wat we wel over het hoofd hebben gezien, was het implementeren van een rate limit op de chatgpt API. Een gebruiker zou nu in principe oneindig requests kunnen sturen om een podcast te vinden,

Een punt van verbetering is dat we aan het begin van het project iets meer tijd hadden kunnen nemen om de exacte functionaliteiten en technische keuzes goed vast te leggen, zodat we daar later minder op hoefden terug te komen. Ook had ik zelf iets meer commentaar kunnen toevoegen in mijn code, zodat het voor anderen nog duidelijker zou zijn wat bepaalde onderdelen doen.

Ik heb veel geleerd over samenwerken binnen een technisch project, het belang van beveiliging in webapplicaties, en het goed communiceren van technische keuzes binnen een team.

---

## Samen ontwerpen

Bij het ontwikkelen van **MatchCast** stond samenwerking voorop. We werkten gestructureerd met een duidelijke taakverdeling en afgesproken regels, zodat iedereen wist waar hij/zij aan toe was. Ieder teamlid had zijn eigen branch in GitHub, wat hielp om overzicht te houden en conflicten in de code te voorkomen. Via de **GitHub Desktop** app konden we efficiënt onze veranderingen pushen en pullen, wat het samenwerken op afstand makkelijk maaakte.

Daarnaast kozen we er bewust voor om vaak fysiek op school samen te werken. Hierdoor konden we elkaar direct helpen bij technische uitdagingen en snel feedback geven op elkaars werk. Deze manier van werken zorgde voor een prettige werksfeer en dat we veel van en met elkaar leerde.

---

## Georganiseerd ontwerpen

Tijdens het project werkten we vanuit een duidelijke **structuur** en **taakverdeling**. Al in een vroeg stadium stelden we gezamenlijke afspraken en regels op voor het schrijven van code. Dit hielp ons om consistent te blijven en goed samen te werken aan de code.

Iedereen werkte vanuit een eigen branch en gebruikte de GitHub Desktop app om veranderingen overzichtelijk te kunnen pushen en pullen. We hielden de main branch schoon en stabiel, en bij het **mergen** zorgden we ervoor dat conflicten meteen gezamenlijk werden opgelost.

Vooral tijdens onze gezamenlijke werksessies op school zorgden we ervoor dat iedereen up-to-date was met de main branch en dat we goed op de hoogte waren van elkaars voortgang. Aan het eind van zo'n werkdag bespraken we altijd wie zich waarmee zou bezighouden in de komende week. Dit zorgde voor een fijne workflow die gedurende het hele project goed werkte.

---

## Professioneel Ontwerpen

Professioneel ontwerpen gaat niet alleen over creatief en technisch bezig zijn, maar ook over goede communicatie, heldere afspraken, strakke planning en duidelijke documentatie.

**Planning**

Ik heb me gedurende het project goed gehouden aan de planning en deadlines. Elke week nam iedereen een eigen taak op zich en ik slaagde er meestal in om mijn taken binnen de gestelde termijn af te ronden.

**Communicatie & Samenwerking**

De samenwerking binnen ons team verliep erg prettig. Onze communicatie was duidelijk en transparant, waardoor het vrijwel altijd helder was wie waar mee bezig was. We gaven elkaar regelmatig opbouwende feedback en durfden open te zijn over verbeterpunten.

**Verantwoordelijkheid nemen**

Vanaf het begin nam ik het initiatief voor het opzetten van het project, zoals het aanmaken van de GitHub-repository, het opzetten van de MongoDB-account en het voorbereiden van de VScode-omgeving. De taken die ik op me nam, voerde ik altijd zorgvuldig uit en waar nodig ondersteunde ik mijn teamleden.

**Documentatie**

Bij het pushen van mijn code zorgde ik ervoor dat ik duidelijke commitberichten schreef die uitleg geven over de aangebrachte wijzigingen. Een verbeterpunt voor mezelf is dat ik meer comments in mijn code had kunnen toevoegen, zodat het voor anderen makkelijker wordt om de werking van de code te begrijpen en snel relevante onderdelen terug te vinden.

---

## Vakkundig ontwerpen

Tijdens ons project hebben we onze vakkennis en technische vaardigheden toegepast om een goed functionerend en onderhoudbaar systeem te ontwikkelen. We maakten gebruik van de juiste tools en programmeerprincipes, zoals het werken met branches in GitHub en het volgen van code-standaarden. Problemen en bugs werden opgelost, wat zorgde voor stabiele en consistente code. Door duidelijke afspraken over structuur en werkwijze te maken, hebben we efficiënt en professioneel kunnen samenwerken.
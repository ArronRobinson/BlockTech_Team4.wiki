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

Om te checken of het allemaal echt heeft gewerkt moest er natuurlijk ook een log in functie komen.

Natuurlijk Arron! Hieronder vind je een nette en duidelijke uitleg die past bij je eerdere tekst over de registratiefunctie. Ik leg uit wat je loginfunctie doet, hoe de JWT-token werkt en wat het doel is van de login limiter. Je kunt deze tekst zo gebruiken in een verslag of documentatie.

---

### ✅ Inlogfunctie, JWT-token en beveiliging met login limiter

Nadat de registratie succesvol was opgezet, ben ik verder gegaan met het bouwen van de **loginfunctionaliteit**. Hierbij heb ik ervoor gezorgd dat gebruikers op een veilige manier kunnen inloggen, hun sessie behouden via een **JWT-token**, én dat de login wordt beschermd tegen brute-force aanvallen met een **login limiter**.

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

### Wat gebeurt er precies?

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

### Wat doet de JWT-token?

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

Om brute-force aanvallen tegen te gaan (waarbij een kwaadwillende meerdere keren achter elkaar probeert in te loggen), heb ik een **login limiter** toegevoegd:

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



 




## Evalueren
## Samen ontwerpen
## Georganiseerd ontwerpen
## Professioneel ontwerpen
## Vakkundig ontwerpen
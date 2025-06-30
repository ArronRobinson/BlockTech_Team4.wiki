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

Binnen het team hebbben we een duidelijke rolverdeling gemaakt waarbij ik de taak als back-ender kreeg. Om te beginnen ben ik gelijk aan de slag gegaan met het opzetten van de database op MongoDB en hiermee een connectie leggen via onze server.js bestand.

<pre lang="javascript"> const uri = `mongodb+srv://${process.env.DATA_USERNAME}:${process.env.DATA_PW}@${process.env.DATA_HOST}/${process.env.DATA_NAME}?retryWrites=true&w=majority`; </pre>

Hiermee creëerde ik een variabel voor alle data die nodig is voor het leggen van een connectie met de database. Uiteraard is alle gevoelige data beveiligd door middel van het gebruik van de '.env' bestand. Met een simpele functie heb ik vervolgens een connectie gelegd.

<pre lang="javascript"> mongoose.connect(uri, {
    useNewUrlParser: true,
    useUnifiedTopology: true,
})
.then(() => console.log("Connected to MongoDB"))
.catch(err => console.error("Error connecting to MongoDB:", err)); </pre>

Hierin is ook te zien dat ik gebruik heb gemaakt van de 'console.log' om er zeker van te zijn of de connectie is gelukt of niet.

Nu willen we natuurlijk de database vullen met... data. Om dit te doen was de volgende stap duidelijk: een registratie functie maken. Hiervoor heb ik eerst in de server.js een schema aangemaakt door gebruik te maken van de module "Mongoose".

<pre lang="javascript"> const userSchema = new mongoose.Schema({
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
}); </pre>

Zo'n schema slaat de aangegeven data van de gebruiker op en kan dit vervolgens doorsturen naar MongoDb wanneer een gebruiker zich aanmeldt. Voor het daadwerkelijk registreren van een gebruiker heb ik de volgende functie geschreven:

<pre lang="javascript"> app.post("/signup", async (req, res) => {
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
}); </pre>

Tijdens het uitvoeren van deze functie worden er verschillenden dingen gedaan. Er wordt specifieke data opgeslagen zoals de 'username', 'email' en 'password'. Vervolgens moet er natuurlijk gekeken worden in de database of deze gebruiker al bestaat of niet en dit wordt heel simpel gedaan door te zoeken of dezelfde email al te vinden is in de database. Als dit het geval is dan krijgt de gebruiker een bericht te zien 'User already exists'.

Ook heb ik nog een beveiliging toegevoegd aan de registratie waarbij het wachtwoord van de gebruiker extra beveiligd wordt. Dit heb ik gedaan door gebruik te maken van de module 'bcrypt'. Deze zorgt er eigenlijk voor dat het wachtwoord van een gebruiker, door middel van een 'hash', extra tekens erbij krijgt waardoor die onleesbaar is wanneer die wordt opgeslagen in database. 

```const hashedPassword = await bcrypt.hash(password, 10);```

Dit is bijvoorbeeld handig voor in het geval dat een database wordt gehacked en gevoelige informatie van gebruikers wordt blootgelegd. Door de hash kunnen de hackers alsnog wachtwoorden van gebruikers niet achterhalen.

Wanneer dit allemaal gelukt is wordt de informatie van de gebruiker opgeslagen in een variabel 'newUser' en wordt deze opgeslagen in de database 




## Evalueren
## Samen ontwerpen
## Georganiseerd ontwerpen
## Professioneel ontwerpen
## Vakkundig ontwerpen
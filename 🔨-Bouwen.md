Eigenlijk alles wat ik heb geleerd tijdens de connect-your-tribe-profile-card heb ik nogmaals weer gebruikt voor de squad-page. Mijn plan van aanpak was om het visitekaartje eerst te gaan bouwen, zonder dat ik data haalde van de whois API. Dit wilde ik pas als laatste toevoegen. Nadat ik alles had gebouwd was het tijd om alle data te gaan ophalen van de API.

## AOS library
Ik heb in de website gebruik gemaakt van de AOS-library. De library voeg je toe in de ```head``` van je ```html``` bestand. Het is een library waar je verschillende fade-in animaties kan gebruiken. 

```html
<!-- Link naar de AOS library -->
  <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">

  <!-- Link naar het AOS script -->
  <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
```

Dit moest ik dan toevoegen onderaan de body om de animaties te kunnen activeren.
```html
<script>
    AOS.init();
</script>
```

Je kon uit verschillende animaties kiezen en ik heb dan gekozen voor de fade-up animatie. De animatie heeft dan een delay en speelt maar 1 keer af.
```html
<h1 class="squad-title" data-aos="fade-up" data-aos-delay="200" data-aos-once="true"><%= squad.name %></h1>
```

## Whois API
Hier heb ik ervoor gezorgd dat als titel, de juiste squad wordt laten zien. Zo weet de gebruiker bij welke squad die aan het kijken is.
```js
<h1 class="squad-title" data-aos="fade-up" data-aos-delay="200" data-aos-once="true"><%= squad.name %></h1>
```

Justus had een college gegeven en daar had hij laten zien dat wanneer een member geen avatar heeft, hoe je dan een placeholder kan toevoegen. Dit heb ik uiteindelijk ook toegevoegd. Ik vind het er netter uit zien wanneer je een vervanging ziet in plaats van helemaal geen avatar.
```js
<div class="img">
 <% if (member.avatar) { %>
   <img src="<%= member.avatar %>" alt="De avatar van <%= member.name %>" />
 <% }else{ %>
   <img src="/img/placeholder.png" alt="Placeholder avatar" />
 <% } %>
</div>
```

Hier haal ik de naam, achternaam en slug van elke member op
```js
<h2><%= member.name %> <%= member.surname %></h2>
<p class="slug"><%= member.slug %></p>
```

Ik had ook een probleem met iedereen hun bio ophalen. Bij mijn visitekaartje was het gelukt om mijn bio op te halen door ```<%= member.bio.html``` in te typen. Maar wanneer ik dit deed voor de squad-page kreeg ik steeds een error. Er stond iets met ```null```. Ik vroeg het aan klasgenoten en die hadden ook hetzelfde probleem. Uiteindelijk ben ik er zelf achter gekomen. Het gaf een error aan omdat iemand niet een bio heeft toegevoegd. Daarom heb ik net zoals bij de avatar een placeholder toegevoegd, maar dan van tekst.
```js
<% if (member.bio) { %>
 <p class="about"><%- member.bio.html %></p>
<% }else{ %>
 <p class="about">Eerstejaars student aan de opleiding FDND</p>
<% } %>
```

## Navigatie
Ik wilde dat je niet alleen mijn squad zag, maar elke squad die er is. Dus heb ik nog twee pagina's toegevoegd die squadA en squadB heten. Ik heb in de index.js voor squad a en b nieuwe variabelen gedeclareerd om de data van de andere squads te kunnen pakken. 
```js
// Squad A
const urlA = "https://whois.fdnd.nl/api/v1/squad/squad-a-2022";
const dataA = await fetch(urlA)
    .then((response) => response.json())
    .catch((error) => error);

console.log(dataA);

// Squad B
const urlB = "https://whois.fdnd.nl/api/v1/squad/squad-b-2022";
const dataB = await fetch(urlB)
    .then((response) => response.json())
    .catch((error) => error);

console.log(dataB);

// Squad C
const url = "https://whois.fdnd.nl/api/v1/squad/squat-c-2022";
const data = await fetch(url)
    .then((response) => response.json())
    .catch((error) => error);

console.log(data);
```

Daarna heb ik een nieuwe route gemaakt voor squad a en squad b
```js
// Maak een route voor de index voor squad A
app.get("/squadA", (request, response) => {
    console.log(request.query.squad);

    response.render("index", dataA);
});

// Maak een route voor de index voor squad B
app.get("/squadB", (request, response) => {
    console.log(request.query.squad);

    response.render("index", dataB);
});

// Maak een route voor de index voor squad C
app.get("/", (request, response) => {
    console.log(request.query.squad);

    response.render("index", data);
});
```

In de index.ejs heb ik dan ook anchor elementen toegevoegd om te kunnen navigeren naar de andere squads.
```js
<nav class="all-squads" data-aos="fade-up" data-aos-delay="200" data-aos-once="true">
        <a class="squads-nav" href="/squadA">Squad A</a>
        <a class="squads-nav" href="/squadB">Squad B</a>
        <a class="squads-nav" href="/">Squad C</a>
    </nav>
```

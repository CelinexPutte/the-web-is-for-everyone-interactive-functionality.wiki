# Analyseren
**20-03-2023:**

Vandaag hebben we de introductie van de sprint gekregen. Ik heb de instructies van de leertaak doorgelezen. Tijdens het lezen heb ik gekeken welke onderdelen ik al herkende uit eerdere sprints en welke nieuw waren. Ook heb ik gekeken hoe ik mijn leervraag (zoekfunctie) kon toepassen in deze sprint. Ik ben er achter gekomen dat ik deze misschien beter voor een andere sprint kan gebruiken, aangezien we nu met formulieren gaan werken.

# Ontwerpen
**20-03-2023:**

Eerst heb ik een overzicht gemaakt van de pagina's op de website:<br>
<img src="https://user-images.githubusercontent.com/112859814/227461167-c57cfe9b-693e-410e-9bae-bae68c2a59f6.jpg" alt="" width=400px><br>
Ik ga mij deze sprint focussen op de pagina 'Book'.

Vervolgens heb ik snel een (breakdown)schets gemaakt:<br>
<img src="https://user-images.githubusercontent.com/112859814/227461163-f4e6ca78-cdc8-45e8-8188-96620758a345.jpg" alt="" width=600px><br>

Als laatste heb ik een wireflow gemaakt:<br>
<img src="https://user-images.githubusercontent.com/112859814/227461168-047359cd-376f-4269-bcf3-f67513238fbc.jpg" alt="">

**27-03-2023:**

Vandaag hebben we een ontwerp opdracht met betrekking tot progressive enhancement gedaan. 

_1. Teken de core functionality van de userstory in een wireflow._<br>
Zorg dat je de verschillende states van het formulier en mogelijke errors tekent.

Deze had ik op 20-03-2023 al gemaakt. Een foto van de wireflow vind je hier boven.

_2. Teken de usable laag._<br>
Bepaal de labels voor de formulier velden en waar ze komen te staan. Bepaal de placeholders van de inputvelden. Schets de feedback als een inputveld wordt geselecteerd en wat krijgt de gebruiker te zien als er niets is ingevuld.

<img src="https://user-images.githubusercontent.com/112859814/229494233-08252240-747d-44b5-a7d0-889640c51961.jpg" alt="" width=600px>
<img src="https://user-images.githubusercontent.com/112859814/229495423-9c8cecf0-6379-4ac5-ab51-af802e0d3b00.jpg" alt="" width=600px><br>

_3. Teken de pleasurable laag._<br>
Help de gebruiker met client side scripting en/of animaties. 

<img src="https://user-images.githubusercontent.com/112859814/229495336-1e0769f1-e193-4758-8268-aac0b9d4af58.jpg" alt="" width=600px><br>

**03-04-2023:**

Vandaag heb ik voor het eerst een controlflow gemaakt. Ik ben begonnen met het tekenen van een site map:

<img src="https://user-images.githubusercontent.com/112859814/230363989-54c485cd-9a89-4c78-bc37-cd18b5b26133.jpg" alt="" height=400px><br>

Vervolgens heb ik de controlflow getekend:

<img src="https://user-images.githubusercontent.com/112859814/230364278-31480cd7-c30f-4a60-bd14-2f1f9053bfa8.jpg" alt="" width=600px><br>

# Bouwen
**22-03-2023:**

Vandaag heb ik mijn project opgezet. Ik ben begonnen met `npm init` om een package.json aan te maken. Vervolgens heb ik met `npm install express ejs` express en ejs geïnstalleerd voor dit project. Daarna ben ik begonnen met mijn server.js bestand op te zetten. Hierbij heb ik gebruik gemaakt van een 'standaard' document om de server te maken. Deze hebben we van Suus gekregen naar aanleiding van het college die ochtend. Ik heb alles wat van toepassing was aangepast (zoals de url en de routes).

Ik heb geprobeerd de route naar de 'book' pagina werkend te krijgen, maar hier had ik wat problemen mee. Uiteindelijk (na even zoeken met docenten) bleek dat ik ergens een haakje teveel had gezet. Hierna werkte het linken naar deze pagina.

Toen alles was klaargezet, heb ik de bestanden van het vorige project gekopieerd naar deze. Ik heb een document `book.ejs` aangemaakt in de views map. Hier heb ik de code van `index.ejs` in gekopieerd en op de plek van de placeholder van de kaart een `<h2>` gezet met 'Book'.

**23-03-2023:**

Aangezien ik de smartzones én reserveringen wilde inladen, moest ik even puzzelen met de routes. Uiteindelijk is het met hulp van Cathelijne gelukt. Dit is hoe we het hebben gedaan in js:

``` js
server.get('/book', (request, response) => {
  let urlSmartzones = `${urlAPI}/smartzones`
  fetchJson(urlSmartzones).then((smartzones) => {
    let id = request.query.id || 'clene4gw60aqg0bunwwpawr1p'
    let url = `${urlAPI}/reservations?id=${id}`
    fetchJson(url).then((reservations) => {
      let data = {smartzones: smartzones, reservations: reservations}
      response.render('book', data)
    })
  })
})
```

Om de ejs documenten wat overzichtelijker te houden, heb ik voor de menubalk met de smartzones een aparte partial gemaakt (aangezien deze op beide pagina's hetzelfde is). Vervolgens heb ik deze met `<%- include('./partials/zones') %>` weer in `index.ejs` en `book.ejs` gezet.

Hierna ben ik begonnen met het formulier voor het reserveren. Ik heb voor deze opdrachtgever al eerder een formulier voor reserveren gemaakt ([sprint 5](https://github.com/CelinexPutte/fix-the-flow-interactive-website)), dus deze kon ik in eerste instantie kopiëren en plakken. Ook heb ik het stukje css daarvan meegenomen.

**24-03-2023:**

Vandaag heb ik voor het eerst een custom scrollbar gemaakt. Eerst had ik de pagina op `overflow: hidden` staan, maar het bleek dat het dan niet duidelijk was dat er meer op de pagina stond. Aangezien ik de standaard scrollbar niet zo mooi vind, heb ik opgezocht hoe je die kan stylen. Dit heb ik op de volgende manier gedaan in css:

``` css
::-webkit-scrollbar {
    width: 5px;
}

::-webkit-scrollbar-track {
  border-radius: 10px;
}

::-webkit-scrollbar-thumb {
  background: var(--purple-color); 
  border-radius: 10px;
}

::-webkit-scrollbar-thumb:hover {
  background: var(--purple-color); 
}
```

Verder heb ik de styling van het formulier nog wat aangepast.

**27-03-2023:**

Vandaag ben ik begonnen met het aanmaken van een `.env` bestandje. Hier heb ik de link naar de API in gezet.

Vervolgens ben ik begonnen met het proberen te posten. Het posten gaat voor mijn opdracht door een reservering voor een smartzone te maken. Zelf begrijp ik er nog niet zo veel van, maar ik was toch zelf begonnen met behulp van het voorbeeld van Suus. Uiteindelijk met de hulp van Cathelijne heb ik de volgende code geschreven in js:

``` js
server.post('/book', (request, response) => {
  console.log(request.body)
  const url = urlAPI + "/reservations"
  request.body.timeStart = request.body.dateStart + 'T' + request.body.timeStart + ':00Z';
  request.body.timeEnd = request.body.dateEnd + 'T' + request.body.timeEnd + ':00Z';

  postJson(url, request.body).then((data) => {
    let newReservation = { ... request.body }
    console.log(JSON.stringify(data), 'hoiiii')

    if (data.success) {
      response.redirect('/?reservationPosted=true') 
    } else {
      const errorMessage = data.message + "Some fields are not filled in (correctly)."
      const newData = { error: errorMessage, values: newReservation }

      let urlSmartzones = urlAPI + '/smartzones'
        fetchJson(urlSmartzones).then((smartzones) => {
          let id = request.query.id || "clene4gw60aqg0bunwwpawr1p"
          let url = urlAPI + '/reservations?id=' + id
            fetchJson(url).then((reservations) => {
              let data = {smartzones: smartzones, reservations: reservations, newData}
      response.render("book", data)
            })
        })
    }
  })
})
```

Daarna heb ik aan het formulier `action="/book" method="post"` meegegeven. Vervolgens heb ik bij de select en input velden nog een `name="..."` toegevoegd. Op deze manier weet de API om welke gegevens het gaat. Het e-mailadres en kenteken zijn nog niet opgenomen in de API en heb ik daarom ook nog geen `name="..."` gegeven.

Toen dat klaar was, ben ik me gaan verdiepen in het datum veld. Ik wilde graag dat de huidige datum meteen ingevuld wordt om het voor de gebruiker makkelijker te maken. Dit heb ik op de volgende manier gedaan in js:

``` js
const dateInput = document.getElementById('date-from');
const dateOutput = document.getElementById("date-till");

dateInput.value = formatDate();
dateOutput.value = formatDate();

function padTo2Digits(num) {
  return num.toString().padStart(2, '0');
}

function formatDate(date = new Date()) {
  return [
    date.getFullYear(),
    padTo2Digits(date.getMonth() + 1),
    padTo2Digits(date.getDate()),
  ].join('-');
}

dateInput.value = new Date().toISOString().split('T')[0];
```

Daarna is het ook nog gelukt om de datum die je als startdatum selecteert automatisch in te laden als einddatum. Dit is de code daarvoor in js:

``` js
dateInput.onchange = () => {
    dateOutput.value = dateInput.value
}
```

Als laatste deze dag heb ik nog een 'invalid' state gemaakt.

**29-03-2023:**

Vandaag ben ik begonnen met het aanpassen van het datum inputveld. In plaats van automatisch de huidige datum pakken, heb ik nu ingesteld dat de gebruiker geen datum in het verleden kan selecteren. Dit heb ik gedaan door het woordje `value` aan te passen naar `min` in het stukje js.

Vervolgens heb ik een `:hover` effect gemaakt voor de submit knop. Ik wilde dat de gradient kleur in een soepele beweging naar een solid kleur zou gaan. Na wat zoeken is het op de volgende manier gelukt in css:

``` css
.submit-button {
    position: relative;
    margin-top: 1rem;
    height: calc(4rem - 1.2rem);
    width: 22rem;
    z-index: 1;
}

.submit-button::before {
    position: absolute;
    content: "";
    z-index: -1;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
    opacity: 0;
    background: var(--purple-color);
    transition: opacity 0.3s linear;
}

.submit-button:hover::before {
    opacity: 1;
}
```

Als laatste heb ik nog wat kleine dingetjes aangepast zoals de icons toevoegen bij 'now availible' en 'occupied', de knoppen 'book now' en 'book later' naar de formulierpagina gelinkt en het if-else statement voor 'now availible' en 'occupied' weggehaald (dit is voor nu te moeilijk i.v.m. rekenen met data en tijd).

**31-03-2023:**

In het kader van progressive enhancement, wilde ik het voor de gebruiker gemakkelijker maken om te reserveren. Het is gelukt om de smartzone automatisch in te vullen als je op 'book now' of 'book later' klikt op de betreffende tegel. De volgende code is hiervoor gebruikt:

``` ejs
<option value="<%= smartzone.id %>" 
    <% if (smartzone.id == selectedSmartzoneId) { %>
        selected
    <% } %>>
    <%= smartzone.name %> (<%= smartzone.address %>, <%= smartzone.town %>)
</option>
```

Daarbij moet wel in het server.js document de selectedSmartzoneId worden meegegeven aan de data.

Verder is het ook gelukt om automatisch de huidige datum in te vullen als een gebruiker op 'book now' klikt. Zie hier de code:

``` ejs
<input type="date" id="date-from" name="dateStart" min="<%= new Date().toISOString().split('T')[0] %>" required 
    <% if (time == "now") { %>
        value="<%= new Date().toISOString().split('T')[0] %>"
    <% } %>>
```

Ook hierbij moet in het server.js document 'time' worden meegegeven aan de data.

**03-04-2023:**

Doordat ik code had toegevoegd om automatisch de smartzone in te vullen, werkte mijn disabled optie 'Choose your smartzone' niet meer. Na wat zoeken bleek dat in het server.js bestand `let id = request.query.id || "clene4gw60aqg0bunwwpawr1p"` stond. Hierdoor vulde hij automatisch 'clene4gw60aqg0bunwwpawr1p' in als er geen id was. Dit was niet de bedoeling als je op 'book' in de navigatiebar klikt. Door 'clene4gw60aqg0bunwwpawr1p' weg te halen werkt het weer zoals ik wil.

# Integreren
**24-03-2023:**

Ik wilde mijn website live zetten via cyclic, maar blijkbaar mag je daar maar 3 repository's op linken. Ik moet dus nu opzoek naar een alternatief.

**25-03-2023:**

Ik heb mijn cyclic pagina van de vorige sprint verwijderd. Aangezien ik met dezelfde website (maar een ander deel daarvan) ben verdergegaan, heb ik dezelfde link gebruikt als voor deze sprint. Zo zijn beide projecten toch nog te zien.

# Testen

**24-03-2023:**

Het ging tijdens de code en design review ook even over de toegankelijkheid. Ik had nog geen lighthousetest gedaan voor de reserveerpagina, dus die deed ik even. Hier de resultaten:

<img src="https://user-images.githubusercontent.com/112859814/227713983-2bca00dc-041e-4d99-a325-f5f10062fa2f.jpg" alt="" width=400px><br>

Die laatste 3 punten komen door de tekst 'smartzones' die boven de tegels staat. Dit contrast is niet goed. Misschien dat ik nog ga kijken naar een iets donkerdere kleur voor de tekst, maar misschien laat ik het zo aangezien die titel niet heel veel toegevoegde waarde heeft vind ik. 

**31-04-2023:**

Vandaag heb ik mijn website getest op een oud apparaat. Ik heb het getest op een iPod touch. Ik weet niet uit welk jaar deze kwam. Wel heb ik opgezocht dat deze gebruik maakte van IOS safari 6. Tijdens het bekijken van mijn eigen website (en andere websites) viel het op dat een groot deel van de css was weggevallen.

Nou heb ik ook geen responsive website, maar mijn website zag er toch wel bijzonder uit:

<img src="https://user-images.githubusercontent.com/112859814/230365080-f0f3df83-b495-4547-95e6-14783450fa02.jpg" alt="" width=400px><br>

Vervolgens heb ik mijn website op verschillende browsers getest. Dit waren wel gewoon de nieuwste versies. Hier mijn bevindingen per browser:

* Firefox: Custom scrollbar is weg, tabben door de website werkt niet optimaal, focus is niet duidelijk.
* Chrome: Werkt zoals verwacht.
* Edge: Werkt zoals verwacht.
* Safari: Werkt zoals verwacht.

Van deze browsers doet alleen firefox iets anders dan de bedoeling is. Waarschijnlijk wordt een custom scrollbar daar niet ondersteund. Misschien dat ik nog een eigen `:focus` ga maken zodat deze op elke browser duidelijk is.

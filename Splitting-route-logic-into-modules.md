## Modules
In node is ieder bestand zijn eigen module. Modules kun je exporteren, en raadplegen in een ander bestand van jouw applicatie. 

je kunt een variabele of functie exporteren, doormiddel van exports; 

``
exports.area = (r) => PI * r ** 2;
``

De functie area wordt op deze manier nu gexporteerd, en deze kun je op een andere plek raadplegen.
Dit doe je doormiddel van: require('path').

Stel, area(r) staat in een bestand genaamd circle.js, dan laad je deze module met:

``
require('./circle.js');
console.log(`The area of a circle of radius 4 is ${circle.area(4)}`);
``
Op deze manier kun je nu de functie gebruiken in jouw andere bestand.

Dit is precies wat ik nodig heb om de logica van routes op te splitsen, zodat server.js geen enorm bestand wordt en dit makkelijker te volgen en onderhouden is.

Ik kan een callback functie van een get request nu in een routes mapje stoppen, in zijn eigen js bestand.
``
const userForm= (req, res) => {
    res.render("createUser.ejs", {
      data
    });
  }

  module.exports = userForm;
``
Deze exporteer ik dan vervolgens vanuit createUserForm.js.

In server.js importeer je vervolgens de route logic: 

``
const userForm = require('./routes/get/userForm.js')

``

en deze kun je dan als callback gebruiken op je routes. 

``
app.get("/add", userForm)
``

Hibbard, James. Understanding module.exports and exports in Node.js. (2019). Geraadpleegd op 10 april 2019, van
https://www.sitepoint.com/understanding-module-exports-exports-node-js/

### express.Router
Na verder onderzoek ben ik gekomen op een bestaande middelware die express aanbied, genaamd Router.
het router object is een soort mini applicatie, die alleen middelware en routes kan uitvoeren. De router zelf gedraagt zich ook als middelware, en zal dus aangeroepen moeten worden met app.use().

Een router maak je in een module, waarop je requests kunt uitvoeren. Hierna exporteer je het router object. Deze kun je vervolgens raadplegen door hem te require-en in je server. Een klein voorbeeld hiervan is een user.js bestand met de volgende code: 

```
const express = require('express')
const router = express.Router()

router.get('/', (req, res) => {
res.render('pagina.ejs', {data}) 
}

module.exports = router
```

In dit voorbeeld is goed te zien dat je de router uit express raadpleegt. Hierna doe je de get request op dit object, en niet meer op express zelf. 

In het server.js bestand raadpleeg je deze router nu met de volgende code: 

```
const userPage = require('users.js');
app.use('/users', userPage);
```
de Router wordt hier geraadpleegd op een get request op de '/users' route. Iets dat opvalt is dat de route van de router zelf geen '/users' meer is, maar gewoon de root '/'. Wanneer de router.get ook op '/users' zou zijn, zou deze namelijk naar '/users/users' refereren. Op deze manier kun je wel een Router maken die bijvoorbeeld alle request in '/users' ophaalt, zoals: '/users/profile', '/users/update', etc. Zo heb je alle requests in 1 bestand is zijn deze makkelijk te vinden en onderhouden. 

Ook kun je gebruik maken van andere soorten requests, zoals get en post gemixt, op dezelfde router in een module.

Zo heb ik er in mijn project voor gekozen om een get en een post request te doen op /login. Deze kunnen requests zet ik nu beide op de root van een Router, in een bestand genaamd login.js.
Hier refereer ik vervolgens naar met 1 regel code: 

```
app.use('/login', login)
```

In plaats van:

```
app.get('/login', login)
app.post('/login', login)
```

Dit maakt de server makkelijk leesbaar en te onderhouden.

Iets waar ik niet uit ben gekomen, is het handelen van een mongoId en het op een juiste manier connecten van de database.

Het lukte mij niet om te database vanuit server.js te exporteren naar andere bestanden. Wat ik ook probeerde, collections bleven undefined. Ik heb dit uiteindelijk opgelost door de database simpelweg in iedere module te connecten waar deze nodig is. Ik ben er echter heilig van overtuigd dat dit niet de juiste manier is. Ik ben op zoek naar een manier om deze 1 keer te connecten en vanuit andere bestanden te kunnen raadplegen, maar dit is mij nog niet gelukt.

Ook had ik een probleem wanneer er een mongoId nodig was. Hiervoor moest ik namelijk een nieuw ObjectID opvragen uit mongodb, maar zodra ik deze functie toevoegde, werkte de applicatie op andere plekken niet meer. Ookal werd deze functie hier nog niet aangeroepen. Wanneer ik de detailpagina functie toevoegde, ging de inlog pagina stuk omdat er ineens delen van de database niet meer bereikt konden worden. Deze staan (voor zover ik kan zien) nergens met elkaar in verbinding. Het is mij niet gelukt om deze error op te lossen, hierdoor staat er nog 2 requests los in de server. 

Wel denk ik dat het een enorme verbetering is voor leesbaarheid en onderhoudbaarheid (mits de bovenstaande problemen opgelost zouden worden). 

Express routing. Express documentatie, geraadpleegd op 14 april, van https://expressjs.com/en/guide/routing.html
& https://expressjs.com/en/4x/api.html#router

Lets build that app. How to Refactor Code into Multiple Files with Router. (2018), geraadpleegd op 14 april van https://www.youtube.com/watch?v=TQU6BWtc3yc&t=56s

Door: Sam
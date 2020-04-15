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

https://expressjs.com/en/guide/routing.html
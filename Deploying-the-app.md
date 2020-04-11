## Wat is Node.js?

node.js is een javascript platform, waarin javascript buiten een browser om gerund kan worden. Met node js kunnen developers gebruik maken van command line tools en server side scripting. 

van: https://nodejs.org/

Een node js applicatie maakt gebruik van een server-side, die bepaalde logica kan hanteren voordat de code naar browser wordt gestuurd. Hierdoor moet er een server draaiende zijn, die dit achter de schermen voor elkaar krijgt.

Tijdens het development proces, draait deze server lokaal, op de laptop van degene die deze applicatie aan het schrijven is. Dit zorgt er echter voor dat gebruikers buiten deze computer om de applicatie niet kunnen raadplegen. Hierdoor is het zaak dat een applicatie online beschikbaar wordt gemaakt.


## Hosting platforms
Er zijn veel opties beschikbaar om een node applicatie to hosten, betaald en gratis, waar je vaak betaald voor de hoeveelheid opslag en netwerk verkeer. 

Een paar voorbeelden van Hosting platforms zijn: AWS, Azure, Heroku en Google Cloud. Ieder van deze platformen bied zijn eigen extra's en gebruikshandleiding.

Ik heb er voor gekozen om Heroku te gebruiken. Heroku staat bekend in zijn gebruiksgemak en het snel online zetten van een applicatie. Daarnaast zijn er veel online tutorials en is er voor documentatie beschikbaar om hierbij te helpen. 

van: https://stackshare.io/stackups/heroku-vs-microsoft-azure
https://geekflare.com/nodejs-hosting-platform/

## Hosting proces 
Om een app te hosten in Heroku, heb je eerst een account nodig. Je dient vervolgens de Heroku CLI lokaal te installeren, zodat je gebruik kunt maken van de Heroku commands. 
Dit kun je verifiëren met: 

``
heroku --version
`` 

Vervolgens log je lokaal in op jouw heroku account door middel van 

``
heroku login
``

Waarna je een toets dient in te drukken en in de browser kunt inloggen. 
Om een applicatie te lanceren naar Heroku, heb je een app nodig in hun systeem. dit kun je toen met de command 

``
heroku create
``

of je kunt dit online doen op de heroku website. Ik heb er voor gekozen om dit online te doen, omdat ik de eerste keer graag visueel mijn opties wilde zien en iets duidelijker inzicht had in wat ik aan het doen was.

Wanneer de repository al een git repository inzit en je hiernaartoe genavigeerd bent, set je een nieuwe remote van heroku waar je jouw repository naar kunt pushen. Dit doe je met:

``
heroku git:remote -a <appNaam> 
``

Hierna deploy je de applicatie op eenzelfde manier als je dit naar git zou doen, door je bestanden te committen en deze te pushen naar de Heroku remote.
 
``
git heroku push master
``

https://www.geeksforgeeks.org/deploying-node-applications/

## Problemen
Dit ging bij mij niet zonder problemen. 

### Logs raadplegen
De eerste keer dat ik de applicatie had gepust, kon ik deze nog niet raadplegen op de site. Hier kreeg ik de optie om de logs te bekijken met:

``
heroku logs --tail
``

--tail zorgt er hier voor dat de huidige logs real-time weergeven worden in de command line. 

Echter, herkende mijn command line deze command niet. Heroku login werkte op dit moment ook niet meer, terwijl ik er zeker van was dat dit in het verleden wel heeft gewerkt. Het probleem lag hier bij de bash shell, Heroku werkt niet altijd even goed met bash. Wanneer ik de command uitvoerde in de windows CMD, werkte deze wel.

### Start script
Het volgende probleem was het midden van een npm start script. Dit was vrij simpel opgelost door een start script toe te voegen aan het package.json bestand. 

### Database connectie
Toen de app gestart kon worden, kreeg ik de error dat de database authenticatie faalde. Logisch, want deze variabelen staan in het .env bestand. Allereerst heb ik deze geprobeerd mee te pushen, (niet slim, en het loste het probleem ook niet op). Na het kijken van Daniel schiffman's video (https://www.youtube.com/watch?v=Rz886HkV1j4&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X&index=20) werd mijn probleem hiermee opgelost. Heroku heeft een eigen config omgeving, waar env variabelen opgeslagen kunnen worden. Dit doe je met: 

``
heroku config:set VARIABALE=value
``

Na het toevoegen van mijn .env variabele was deze error opgelost. 

### Geen connectie met de applicatie
Alle duidelijke errors waren hiermee verholpen. Hierna kreeg ik enkel een H10 error op ieder pad dat ik wilde raadplegen. Volgens de heroku documentatie betekent dit: "app crashed", en is er geen verdere informatie waar dit aan kan liggen.

Na veel googelen kwam ik er achter dat heroku zijn eigen port kiest, en dat je deze dus niet kunt hardcoden, zoals je lokaal wel kunt doen.
Ik heb mijn port variabele aangepast naar: 

``
const port = process.env.PORT || 3000;
``

Wat aangeeft dat er eerst gezocht wordt naar een port variabele in de .env, en wanneer deze niet gevonden wordt, de port toch op 3000 gezet wordt. 
https://stackoverflow.com/questions/28706180/setting-the-port-for-node-js-server-on-heroku

### Changes pushen naar Heroku
Na het aanpassen van mijn server bestand, moest ik deze opnieuw pushen naar Heroku. Ik kreeg echter dat deze branch al up te date was met wat ik wilde pushen, wat uiteraard niet het geval was. 

Dit kwam blijkbaar, omdat mijn master branch gepusht werd, terwijl ik eigenlijk de development branch wilde pushen, omdat dit in ons geval de branch is die wij willen testen.
Uiteindelijk is dit mij gelukt door dit aan te geven in de push command met:

``
git push heroku development:master 
``

https://stackoverflow.com/questions/21947406/git-push-heroku-master-says-everything-up-to-date-but-the-app-is-not-current

Nu deze eindelijk gepusht werd, waren alle error verholpen en staat de app nu live op: 
http://datingapp-cmd.herokuapp.com/

## Deploy via github
Heroku geeft ook een optie om een gekozen branch te deployen via een github connectie.
Je kunt er hier voor kiezen om de app jouw github code te laten gebruiken en deze online te zetten, je kunt er zelf voor kiezen welke branch er gedeployed wordt. Ook kun je er voor kiezen om deze automatisch te laten deployen, echter moet je er dan wel altijd voor zorgen dat de code op github 100% werkt. 






Door: Sam
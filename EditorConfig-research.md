# EditorConfig

## Wat is EditorConfig?

Met EditorConfig kunnen er consistente code styles vast gehouden worden als meerdere mensen aan het werken zijn met hetzelfde project. Hierdoor wordt de code makkelijker te begrijpen en ziet het er mooier en verzorgder uit. Je maakt een bestand aan waarin je alle regels beschrijft. Maar om dit te laten werken heb je voor bijvoorbeeld Visual Studio Code en Atom plugins nodig. En om het te laten werken met node moet je code toevoegen in je server.

### Code voor EditorConfig

Installeren van EditorConfig via terminal.

`$ npm install editorconfig`

Code die in de server zoekt naar de .editorconfig bestand.

![Code voor server](https://user-images.githubusercontent.com/51541543/79167766-84ac7200-7de8-11ea-98cb-78c9a8e2c1c6.png)

### Bestand format

![Bestands formaten EditorConfig](https://user-images.githubusercontent.com/51541543/79222891-a3e2e800-7e58-11ea-8d71-d646827f1dd6.png)

afbeelding van [https://editorconfig-specification.readthedocs.io/en/latest/](https://editorconfig-specification.readthedocs.io/en/latest/)

Namen van secties in EditorConfig bestanden zijn filepath globs. En je kan dus secties matchen met wildcards om zo het zoeken van dingen makkelijker te maken. Een wildcard is een symbool wat gebruikt kan worden inplaats van een class van karakters. Met deze wildcards kan je dus makkelijker en efficiënter zoeken.

![Glob expressions](https://user-images.githubusercontent.com/51541543/79223493-bad60a00-7e59-11ea-936d-ddcc8a57608b.png)

afbeelding van [https://editorconfig-specification.readthedocs.io/en/latest/](https://editorconfig-specification.readthedocs.io/en/latest/)

Met twee backslashes (//) kan je karakters escapen zodat het niet gelezen wordt als een speciaal karakter. Een sectie mag maar 4096 karakters lang zijn anders worden ze genegeerd. 

### EditorConfig bestand processing

Wanneer een bestand wordt gegeven aan EditorConfig wordt er gezocht naar een .editorconfig bestand. Als een .editorconfig bestand niet de root op true heeft staan wordt er verder gezocht tot er een bestand gevonden wordt waar de root wel op true staat.

### Key-value pairs

Een EditorConfig file maakt gebruik van key value pairs die van elkaar worden gehouden met een is teken (=). Alle key value pairs moeten onder een sectie zitten om te kunnen werken behalve de root. 

![Key value pairs EditorConfig](https://user-images.githubusercontent.com/51541543/79235106-794e5a80-7e6b-11ea-9bb9-6618fce1293b.png)

Pair keys zijn hoofdletter gevoelig en moeten kleine letters zijn. Het maximale aantal karakters voor een key pair is 50 karakters en het maximale aantal karakters voor een value pair is 255 karakters. 

## Bronnen:

EditorConfig Team. (z.d.). EditorConfig. Geraadpleegd op 14 april 2020, van [https://editorconfig.org](https://editorconfig.org)

editorconfig. (2018, 15 februari). Editorconfig/editorconfig-core-js. Geraadpleegd op 14 april 2020, van [https://github.com/editorconfig/editorconfig-core-js#readme](https://github.com/editorconfig/editorconfig-core-js#readme)

EditorConfig Team. (z.d.-b). EditorConfig Specification — EditorConfig Specification documentation. Geraadpleegd op 14 april 2020, van [https://editorconfig-specification.readthedocs.io/en/latest/](https://editorconfig-specification.readthedocs.io/en/latest/)

Wildcards. (z.d.). Geraadpleegd op 14 april 2020, van [https://tldp.org/LDP/GNU-Linux-Tools-Summary/html/x11655.htm](https://tldp.org/LDP/GNU-Linux-Tools-Summary/html/x11655.htm)

LINFO. (2006, 17 juli). How to use wildcards, by The Linux Information Project (LINFO). Geraadpleegd op 14 april 2020, van [http://www.linfo.org/wildcard.html](http://www.linfo.org/wildcard.html)
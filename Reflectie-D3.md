## inleiding

Op deze wikipagina zal ik reflecteren op mijn ervaring met D3. Ik zal benoemen hoe ik het werken met D3 heb ervaren en waar de struikelblokken lagen. Ik zal op deze pagina niet dieper in gaan op de werking van mijn code. 

### Understanding

Toen ik begon met D3 leek het allemaal vrij duidelijk. We hebben uitleg gekregen over het aanmaken en tekenen van svg elementen en hebben voorbeelden gezien van de verschillende mogelijkheden van D3. Tijdens het maken van de eerste visualisatie heb ik een voorbeeld gebruikt en ben vervolgens het voorbeeld gaan aanpassen. Ik ben alle regels gaan aanpassen om te zien wat er veranderde aan de visualisatie. Dit heeft een heleboel dingen duidelijk gemaakt. Zoals de grootte van de bubbels in mijn bubble chart die zich aanpassen aan de grootte van het svg element waar ik het in heb gestopt.

Ik ben vervolgens gaan experimenteren met het toevoegen van elementen. Dit ging verrassend makkelijk. Ik heb zelf een tooltip toegevoegd zonder dit uit een voorbeeld te halen. Ook het toevoegen van transities was goed te doen. Een paar korte youTube video's kijken en ik kon al snel de transities zelf toevoegen.

### De stuggle

Na 2 weken werken met D3 dacht ik dat ik het behoorlijk goed door had. Maar toen was het tijd om de update functie te schrijven. Ik heb echt heel lang aan deze functie gewerkt om het werkend te krijgen. Ik heb video's gekeken om de precieze betekenis van `.enter()` en `.exit` `.remove` te begrijpen. Ik dacht heel lang dat ik in mijn update functie opnieuw elementen met `.enter()` binnen moest halen. Later (door mijn klasgenoot Chazz) begreep ik dat dit niet het geval is. Toen ik dit eenmaal uitgelegd had gekregen begreep ik hoe de flow van deze functie in elkaar moest zitten.

### Online documentatie

De online bronnen voor informatie heb ik gemengde gevoelens over. De voornaamste bronnen die ik heb gebruikt zijn

* YouTube
* Observable
* Vizhub
* Stack Overflow

Stack overflow was in veel gevallen behulpzaam maar uiteraard alleen geschikt voor hele specifieke gevallen. Youtube video's waren heel nuttig voor de basic dingen van D3. Opvallend was dat er val moeilijkere onderwerpen vrijwel geen video's te vinden waren. Als ze wel te vinden waren bleken ze altijd heel oud te zijn en niet meer relevant. Vizhub is een prettig platform om in te werken. Jammer aan vizhub is dat je allen projecten moet forken voordat je er mee aan de slag kan. Ook als je zelf een project wilt maken zonder voorbeeld ben je verplicht om een ander project te forken. Observable staan veel D3 visualisatie op en google brengt je ook vaak naar een voorbeeld op Observable. het lastige is dat Observable vreemd de code weergeeft. Hierdoor is het moeilijk te begrijpen wat er daadwerkelijk gebeurt. 

## Conclusie

D3 is een hele toffe tool om interactieve visualisaties te maken. En aan de voorbeelden te zien zijn de mogelijkheden oneindig. De basis is goed te begrijpen en word ook online goed gedocumenteerd. Maar wanneer je wat ingewikkeldere dingen wilt toepassen zoals updates voelt het voor mij als een hele grote stap die je moet maken om dit te begrijpen. Ook de documentatie van de lastige aspecten vind je veel minder online. Dit is waardoor D3 erg lastig wordt om op te pakken voor mij.
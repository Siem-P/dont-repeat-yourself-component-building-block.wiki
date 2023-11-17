
## Morphological chart

<img src="https://github.com/Siem-P/dont-repeat-yourself-component-building-block/assets/64197688/d6e70b18-07f0-43c6-b521-dad56e5c1e9a" width="500">

## Variatie schetsen

<img src="https://github.com/Siem-P/dont-repeat-yourself-component-building-block/assets/64197688/99fe8fe5-a923-4edb-b917-c14dae720190" width="500">

## Breakdownschetsen

<img src="https://github.com/Siem-P/dont-repeat-yourself-component-building-block/assets/64197688/ffbdf5f0-d1e1-4d63-bbea-234d3b1c0d46" width="500">

**HTML**

Voor de HTML heb ik niet zo veel in gebruik. Ik heb wel gelet op het gebruik van juiste HTML en daarbij gedacht aan de toegankelijkheid. 

Tijdens het ontwerpen heb ik een schets gemaakt van de breakdown. Hierbij heb ik een gebruik gemaakt van de volgende Elementen:

* `<form>`
* `<label>`
* `<input>` + Attribuut Placeholder
* `<button>`
* `<svg>`

**CSS**

In de CSS zal ik dan onder andere deze properties gebruiken.

* display: flex;
* border-radius
* :hover, :focus
* background-image: url()

### Responsive design
Voor het **responsive design** van mijn component heb ik display: flex; toegepast.
Daarnaast had ik misschien verschillende variaties kunnen testen. Maar ik ben met het automatisch re-sizen gegaan, omdat dat iets makkelijker was in de huidige pagina.

### Progressive enhancement / toegankelijkheid
Een **progressive enhancement** in dit ontwerp is het het ontzichbaar maken van de zoek knop. Als JavaScript enabled is dan verstop ik de zoekknop op een **toegankelijke** manier met het 'hidden' attribuut.

Daarnaast wilde ik ook nog het zoek/filter script enhancen, door middel van een live filteren als er naar iets gezocht wordt. Mocht JavaScript niet werken dan zou de zoek knop hier de afhandeling verwerken en resultaten terugsturen naar de client. Hiervoor zou ik het huidige script moeten herschrijven, omdat deze nu de bestaande <p> elementen zoekt en daaruit een filtering maakt.


### Toegankelijkheid 

In het ontwerp heb ik een placeholder en een <label> gebruikt. Als er getypt wordt in de zoekbalk verdwijnt de placeholder natuurlijk, om dit probleem te tackelen heb ik een label eromheen geplaatst die lijkt op een titel, maar tegelijk meer betekenis geeft aan de zoekbalk.






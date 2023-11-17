## Bouwen van het zoekbalk component

Voor het bouwen van dit component wilde ik ook met dynamische data/attributen werken. Dit heb ik dan ook mooi toe kunnen passen in twee verschillende pagina's. De zoekbalk wordt op meerdere plekken gebruikt met een net iets andere context elke keer. Dus daarom moet dit dynamisch geregeld kunnen worden.

### Dynamische attributen 

```HTML
<SearchBar
   LabelValue="Search players to add"
   InputPlaceholder="Type player name"
   InputId="search-player"
></SearchBar>

&& 

<SearchBar
  LabelValue="Search team to add"
  InputPlaceholder="Search team..."
  InputId="search-team"
></SearchBar>
```

Voor de volgende keer ga ik de Input velden in een form ook in een aparte component zetten. Zodat ik nog meer op de web-standaarden kan blijven, in plaats van elke keer weer heel veel attributen moet definiëren. Dit is namelijk ook extra werk.

### SearchBar component 

In de component heb ik dan de benodigde elementen gebruikt voor een nette toegankelijke form.

```Svelte
<form on:submit|preventDefault={handleSubmit}>
        <label class="subtitle-medium" for="{InputId}">{LabelValue}</label>
        <div>
            <!-- Met de bind:value  -->
            <input class="searchBar" bind:value={InputText} name="{InputName}" id="{InputId}" type="search" placeholder="{InputPlaceholder}" >
            <button type="submit" id="searchButton" title="Search"></button>
        </div>
    </form>
```

Voor de toegankelijkheid van dit formulier heb ik in de `<input>` een placeholder met een variabele, deze wordt vanuit de pagina waarin dit component is geïmporteerd gedefinieerd. Daarnaast - als er content in de zoekbalk staat - moet er een label aanwezig zijn om de toegankelijkheid te kunnen waarborgen. Deze label heb ik zo gemaakt dat het lijkt op de heading van de sectie, maar gelijk ook meer verteld over de zoekbalk.

Met de 'bind:value' kan ik later de input gebruiken om een zoekopdracht uit te voeren. Hiervoor moet ik wel het zoekscript nog herschrijven, omdat dat niet werkt met de huidige opmaak.

### Progressive enhancement

De standaard van dit component is natuurlijk het zoeken naar records met een zoekknop, maar als JavaScript enabled is dan zorg ik ervoor dat de zoekknop weg is en er live resultaten tevoorschijn komen tijdens het zoeken. De zoekknop laat ik verdwijnen met dit stukje JavaScript:

```JS
onMount(() => {
        
        let jsEnabled = true;
        // Progressive Enhancement -Als er live naar resultaten gezocht kan worden.
        // Zo niet, laat dan de zoek knop zien.
        if (jsEnabled) {
            let searchButton = document.querySelector('#searchButton');
            searchButton.setAttribute('hidden', 'true');
            console.log(searchButton);
        }
    });
```

### Spelen met CSS

Tijdens het zoeken naar enhancements voor de zoekbalk heb ik geprobeerd om met de CSS Selectors iets leuks te doen. Ik wilde proberen om een soort if-statement te maken middels deze selectoren. Maar ik denk dat ik net iets te complex aan het denk was. Hoewel ik het er wel in heb laten staan om te testen, heb ik wel weer wat nieuws geleerd hier over.

* ::not 
* :placeholder-shown

Zie mijn [Codepen](https://codepen.io/siem-p/pen/oNmogqy) testje
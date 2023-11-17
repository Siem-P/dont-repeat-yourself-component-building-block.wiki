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



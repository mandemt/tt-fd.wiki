## Join, enter, update, exit
* enter is de net nieuwe data die is binnengekomen
* update is de data die al in de visualisatie zat
* exit is de data die uit de dataset verdwenen is.

### Join

`join()` geeft aan dat er data naar de visualisatie gestuurd wordt. Alles binnen de `join(  ) ` geeft aan wat er met de data gaat gebeuren.
Binnen deze functie vallen dus `enter, update, exit` . Deze objecten kunnen attributes krijgen om per soort data aan te passen hoe ze er bijvoorbeeld uitzien

Voorbeeld:

```js
const rect = groep.selectAll('rect').data(new_data).join
```

Hierin wordt de data toegevoegd aan de bar `rect` en deze data wordt dan aangepast aan de hand of ze nieuw zijn, al bestonden of juist verwijderd zijn.

`selectAll` is een functie van D3 die alle objecten selecteren die voldoen aan de tag naam tussen de haakjes. wat tussen de haakjes van `.data()` zit, is de data die wordt meegegeven bij het oproepen van de update() functie. 

### Enter

Nieuwe selectie met niet gevisualiseerde data

Je kunt hier bijvoorbeeld een kleur aanpassen of iets anders aan de styling, zodat de net binnengekomen data te onderscheiden is van de oude data. Je kunt dit doen door de oude objecten `enter` een `attribute` te geven om iets aan deze objecten te veranderen. 

Voorbeeld: 

```js
 (enter) => { //  alle data die nog niet gevisualiseerd is en gemaakt moet worden
            const rect_enter = enter.append('rect').attr('x', 0); // zorg dat de bar een <rect> element is die 0 pixels van de x as staat
            return rect_enter;
        }
```

`rect_enter` zijn de vierkanten die worden toegevoegd aan elk binnenkomend datum. Deze krijgt een attribute die de x-verplaatsing aangeeft, in dit geval staat iedere bar dus 0 pixels van de y-as af.
### Update


Update zorgt voor de gegevens die al in de visualisatie zaten worden aangepast als dat naar wens is. Als er alleen `update` wordt meegegeven, veranderd er niets. `update` is de groepsnaam van alle data die al in de visualisatie zat. Ook deze data kan een aparte styling krijgen of verplaatsen. 

### Exit

Exit is alle data die niet meer opgevraagd is en dus niet tot de data behoort die bij de visualisatie inbegrepen zit. Je kunt aangeven wat er met deze data gebeurt. Zo kunnen de rectangles veranderen van grootte of ergens wegvliegen. Als er gewoon `remove()` wordt gebruikt zullen deze rectangles met de data mee verdwijnen uit de visualisatie. Zo komen er niet meerdere visualisaties naast elkaar te staan als daar niet om gevraagd wordt en zal in dit geval alleen de data die aan de `<select>` value voldoet in de visualisatie staa.n



### axisTop() functie

axisTop houdt in dat je een horizontale as voor de bovenkant van de grafiek maakt. Je geeft tussen de haakjes een scale mee die bepaald over welk deel de waarden worden verdeeld. Voor deze schaal gebruik je bijvoorbeeld een range in pixels. D3 zet genereert dan een interval met een punt met de waarde erboven.

Er bestaat ook axisBottom, axisLeft en axisRight en deze werken hetzelfde, maar dan met een andere positie.

### Transition() functie

Een transition is een D3 functie die zorgt voor een soepele overgang van de gebeurtenissen zoals `update`, etc.
Je kunt in een transition aangeven wat er gebeurt met de betreffende objecten en waar ze bijvoorbeeld heen gaan. Als er alleen transition gebruikt wordt, zal een ingebouwde functie uitgevoerd worden die zelf zorgt voor een overgang. Echter is er ook een `.duration()` die zorgt voor hoe lang het duurt en een `.ease` die zorgt voor de manier van overvloeien.
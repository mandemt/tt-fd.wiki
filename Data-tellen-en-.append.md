### Data tellen

Met deze functie tel ik de data in de dataset: 

Eerst maak je de lege arrays:

```js
 let count = [] // nieuwe array met alle geselecteerde antwoorden uit de dataset
 const counts = [] // nieuwe array met alle getelde geselecteerde antwoorden
 var geteldeArray = [] // nieuwe array om met bijbehorende labels zodat ook string gebruikt kan worden
```

Daarna zorg je dat je de variabele selecteert die je wilt tellen:

```js
        let vraag = this.value // De gefilterde vraag
        data.forEach((filter, index) => { // ga door alle regels in het .json bestand heen
            const variable = data[index][vraag] // zoek de variabelen die voldoen aan de waarde die is aangegeven in <select>
            count.push(variable) // zet alleen deze vragen in een lege array
        })
```

met `forEach` pak je elke regel uit de dataset los en ga je ze af. Alle variabelen die voldoen aan de `variable` worden naar count[] gepusht.

Nu het tellen:

```js
   count.forEach(function (x) { // neem elke regel uit deze array appart
            counts[x] = (counts[x] || 0) + 1; // voor iedere keer dat iets voorkomt, wordt de waarde +1
        });

```
Elke keer dat een waarde vooorkomt wordt er 1 bij opgeteld waardoor je dus de frequentie van de variabele krijgt.

Eventueel kan je deze nog netjes in een nieuwe array zetten voor een beter overzicht:

```js
 let getal = Object.keys(counts) // de variabelen
        let waarde = Object.values(counts) // de waarden
        getal.forEach((x, index) => { // van alle variabelen
            const aantal = waarde[index]; // hoevaak het voorkomt is de waarde van de variabele
            geteldeArray.push({
                "getal": x, "keer": aantal // in de nieuwe array wordt de data netjes gepresenteerd
            })
        })

```

### .append()

Met append kun je gemaakt elementen toevoegen aan een ander DOM element. Zo kun je bijvoorbeeld eerst een div maken met `createElement`, maar met D3 hoeft dat niet, je kunt ze dan selecteren met `d3.select('div')`. Door deze dan ergens aan toe te voegen wordt het element automatisch gecreëerd.  


Dit is handig, omdat je dan niet eerst iets hoeft te creeeren en dan weer toe te voegen. Bijvoorbeeld voor de bars in een barchart. Deze worden vanzelf toegevoegd per datum.
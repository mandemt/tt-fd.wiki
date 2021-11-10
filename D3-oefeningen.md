### D3 installeren

Om D3 te kunnen gebruiken op mijn lokale MAMP server, moest ik een script invoegen in de html pagina. Dat bestaat uit de volgende regels:

```html
<script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
<script>
const div = d3.selectAll("div");
</script>
```

## Oefening 1

Ik heb voor iedere oefening een nieuwe index.js aangemaakt om zo de oude versie te behouden. Ik heb variabelen hun naam veranderd om te begrijpen wat er gebeurt. 

De marges van objecten stel je in als variabele in javascript, in plaats van in css. Dit is handig omdat je als je met schalen gaat werken snel de breedte en hoogte van het element kunt krijgen. 

Daarna maak je de svg aan. Dat is het canvas waar de grafiek in komt. De svg maak je vast aan de body met deze regel:

```js

const plaatje = d3.select('body').append('svg') // body krijgt een svg element
    .attr('width', width+margin.left + margin.right)  // breedte van svg
    .attr('height', height+margin.top + margin.bottom) // hoogte van svg
``` 

In dit canvas zit een groep met rechthoeken. De groep is een `<g>` element en het rechthoek `<rect>`. 

De data array:
```js
  const data = [10,20,30,40,50,60];
```

Nu heb ik de elementen die nodig zijn voor de bar chart. Alleen het rechthoek moet nog de grootte aangeven van de getallen in de data array.


```js
vierkant
    .attr('height', bar_height) // hoogte van de balk wordt toegevoegd aan ieder vierkant
    .attr('width', (a) => a * 7) // De breedte ook, maar dan keer zeven om de schaal op orde te brengen
    .attr('y', (data, i) => i*(bar_height+5)) // De ruimte tussen iedere balk is vijf pixels.
```

In de oefening daarna moet ik de titel verbinden aan elke bar. In dit geval dus welke stad bij welke temperatuur hoort. 

```js
(enter) => {
        const rect_enter = enter.append('rect').attr('x', 10); // de balk wordt toegevoegd 
    titel.append('title'); // de titel wordt eraan toegevoegd
    return rect_enter;  // balk mét titel wordt weer teruggekeerd
    }
```

Dit is tot nu toe het resultaat:

<img src="https://github.com/mandemt/tt-fd/blob/main/images/d3tutorialresult1.png" height="500"> </img>

Daarna filter ik op bijvoorbeeld een stad, of temperatuur. Ik krijg dan alleen de resultaten te zien van de data die aan de eigenschappen voldoen.

Het filter wordt in dit voorbeeld toegepast door op de checkbox te klikken op de html pagina. Hierdoor wordt er gecontroleerd of het vakje is aangevinkt of niet. Op basis daarvan wordt er een functie uitgevoerd:

```js
d3.select('#filter-us-only').on('change', function () { // defineren en eventlistener
    const checked = d3.select(this).property('checked');  // const checked is de eigenschap van het vakje
    if (checked === true) { // als het vakje is aangevinkt
        const filtered_data = data.filter((d) => d.temperature >= '60'); // filter data met alle temperaturen boven de 60 Fahrenheit
        update(filtered_data) // update deze data
    }
    else { // als het vakje niet is aangevinkt
        update(data); //  gebruikt de normale data, er gebeurt niks met de data
    }
```


Resultaat:

<img src="https://github.com/mandemt/tt-fd/blob/main/images/d3tutorialresult2.png" height="500" > </img>


In de laatste stap leer je het animeren en je kunt daarvoor instellen wat er veranderd:
```js
vierkant.transition() // transition voor het blok
    .duration(2000) // hoe lang het duurt
    .attr('height', yscale.bandwidth())  // zorgt dat het aantal blokken worden verdeeld over de y-as en geen vreemde gaten ontstaan
    .attr('width', (d) => xscale(d.temperature)) // breedte is de temperatuur
    .attr('y', (d) => yscale(d.location.city)); // de schaal is het aantal steden

```







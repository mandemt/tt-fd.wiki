### Rectangle

Een rectangle is een rechthoek / vierkant die je kunt maken in HTML als deze zich in een `<svg>` tag bevindt.
De tag hiervoor is `<rect>` en je kunt deze eigenschappen meegeven zoals `width` en `height` voor de grootte, maar ook `fill` om de kleur aan te geven. Dit is dus iets anders dan een `background-color` en ook de `border` is anders. Een border noem je namelijk een stroke, en deze stroke kan je een kleur geven en een breedte met bijbehorende properties.

Dit is de code voor een vierkant:

```html
<svg width="10em" height="10em">
        <rect width="10em" height="10em">
        </rect>
    </svg> 

```
```css
svg rect {
    fill: orange;
    stroke: blue;
    stroke-width: 10px;
}

```

Resultaat:

 <img src="https://github.com/mandemt/tt-fd/blob/main/images/svgsquare.png" width="200"></img>



### Circle

Een circel maak je aan met de tag `<circle>` en de eigenschappen die je hier inline kan geven is `cx, cy en r`. 

* cx geeft de x verplaatsing aan van de kern van de cirkel.
* cy geeft de y verplaatsing aan van de kern van de cirkel.
* r geeft de straal aan. Als je dus een cirkel wilt maken van 400 pixels breed, geef je r mee als 200.

Voorbeeld:

```html
 <svg width="120px" height="120px">
        <circle cx="60" cy="60" r="50" fill="orange" stroke-width="10px" stroke="blue" />
    </svg>
```
```css
svg cirlce{
    fill:orange;
    stroke:blue;
}
```

Resultaat:

 <img src="https://github.com/mandemt/tt-fd/blob/main/images/svgcircle.png" width="200"></img>



### Path

Met een path kun je elke vorm maken die je maar wilt. Het is wel erg complex. Je geeft in het path element namelijk een soort commando' s mee die hij dan uitvoert door te tekenen. Je kunt het path vertellen om naar een bepaald punt te bewegen (M). Daarna kun je zeggen om een horizontale (H) of verticale (V) lijn (L) te tekenen en naar welke coordinaten toe. Het is moeilijk om aan een regel te kunnen zien wat de vorm gaat worden. Toch is het handig om organische vormen te maken in plaats van alleen rechte lijnen toe te passen.

Voorbeeld:

```html
    <svg width="500" height="500" >
            <path d="M 100 100 L 300 100 L 200 300 z"
        fill="white" stroke="black" stroke-width="10" />
    </svg>
```
Waar het om gaat bij het tekenen is dit stukje code:
```
d="M 100 100 L 300 100 L 200 300 z
```

* `d` staat voor dat er commando's uitgevoerd moeten worden.
* `M` staat voor move, dit is het punt waar de tekening moet beginnen. In dit geval begint de tekening dus op 100 vanaf x en 100 vanaf y.
* Daarna wordt er een lijn `L` aangegeven. Het eerste getal betekent dat de lijn zich 300 pixels vanaf de rand naar rechts beweegt. Vervolgens btekent het tweede getal dat hij in deze lijn ook 100 pixel naar beneden gaat van bovenaf. De lijn gaat eigenlijk naar de coordinaten (300,100).

 <img src="https://github.com/mandemt/tt-fd/blob/main/images/svgtriangle1.png" width="100"></img>

Vervolgens begint er een nieuwe lijn. Hierin gaat er een lijn naar (200,300) dus 100 pixels weer naar links en 300 pixels naar beneden waardoor een schuine lijn onstaat. 

 <img src="https://github.com/mandemt/tt-fd/blob/main/images/svgtriangle2.png" width="100"></img>

Als je deze punten met elkaar wilt verbinden geef je dit aan met z om het tekenen te beeindigen.

Dit is het resultaat:

 <img src="https://github.com/mandemt/tt-fd/blob/main/images/svgtriangle3.png" width="100"></img>



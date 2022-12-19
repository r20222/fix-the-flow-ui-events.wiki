## Analyseren

Het analyseren van de opdracht begon al bij de les die we kregen van Justus. Dankzij het duidelijke voorbeeld van de HTML, CSS en Javascript begon ik het langzaam te begrijpen. Na de les konden we het voorbeeld terugkijken en bestuderen. Dit deed ik waardoor ik al snel doorkreeg dat ik dit ook zo kon gaan doen. Nadat ik de connectie tussen javascript en CSS begreep, en ook de CSS Keyframes kon ik zelf dingen gaan bedenken.


## Ontwerpen

![IMG_20221213_142829 2602](https://user-images.githubusercontent.com/101579892/207334339-0cbbbc07-1b17-4432-bbe1-e871c4b70580.jpg)
![IMG_20221213_142815 2601](https://user-images.githubusercontent.com/101579892/207334440-f7f4937e-427b-4d15-8e5b-3a963b0e5bfb.jpg)

Hierboven heb ik 10 schetsen gemaakt van acties die de knoppen zouden kunnen gaan uitvoeren.

knop 1: Als je op de button klikt dan draait deze een rondje.

knop 2: Als je op de knop klikt dan beweegt deze heen en weer.

knop 3: Als je op de knop klikt dan botst deze tegen de muur aan en draait deze rond.

knop 4: Als je dubbelklikt op de knop dan veranderd de knop van kleur.

knop 5: Als je klikt op de knop wordt deze groter.

knop 6: Als je op de knop klikt dan wordt deze langer.

knop 7: Als je klikt op deze knop dan flipt deze knop om.

knop 8: Als je op deze knop klikt dan wordt deze eerst langer en gaat dan een soort hangen.

knop 9: Als je met de muis over deze knop heen gaat dan komen er een soort discokleuren.

knop 10: als je met de muis op de knop staat en je gebruikt dan het muiswiel dan wordt het een vierkant.


![IMG_20221218_113559 2612](https://user-images.githubusercontent.com/101579892/208442346-008e71e6-eeb3-48bb-87c6-456f07d7435d.jpg 'width:200')

Knop 11: Als je op deze knop klikt dan wordt deze een paar keer groter en kleiner met verschillende kleuren.

![IMG_20221218_113606 2613](https://user-images.githubusercontent.com/101579892/208442697-8d4be336-a59d-4f3d-98e1-8415c681391b.jpg)

Knop 13: Als je klikt op deze knop dan wordt deze kleiner en veranderd in een bal en rolt dan van de pagina af waarna deze terugrolt.

![IMG_20221218_113833 2610](https://user-images.githubusercontent.com/101579892/208444018-a684b955-167f-4084-ad4e-69a5eb9f7199.jpg)

Knop 14: Als je klikt op deze knop wordt deze groter en krijgt een dubbele border.

Knop 15: Als je klikt op deze knop dan verdwijnt deze omdat deze zo klein wordt, daarna komt deze weer terug.

![IMG_20221218_113620 2614](https://user-images.githubusercontent.com/101579892/208444571-f6be805e-c284-4e1b-a055-0090e0964455.jpg)

Knop 16: Na het klikken op deze knop beweegt de tekst naar voren waardoor hij bijna uit de button verdwijnt.

Knop 17: Na het klikken verdwijnt de tekst bijna helemaal naar onderen.

![IMG_20221218_113624 2611](https://user-images.githubusercontent.com/101579892/208445012-9f789429-afc9-4d1d-8ea4-af33cff06c45.jpg)

Knop 18: Nadat je op deze knop hebt geklikt wordt de tekst erin zo groot dat deze uit de knop treed.

Knop 19: Nadat je klikt op deze kno verdwijnt deze en komt dan weer vanaf onder naar boven tevoorschijn.

![IMG_20221219_151434 2616](https://user-images.githubusercontent.com/101579892/208445577-79650d48-d41b-4eff-88e3-965602f0ebfc.jpg)

Knop 20: Na het klikken veranderd de tekst in code.


## Bouwen

Bij het bouwen heb ik in het begin nog een beetje gespiekt bij het voorbeeld. Ik snapte al hoe toggle een class toevoegd en weghaald in de HTML maar CSS Keyframes waren nog helemaal nieuw voor mij. Ook animationend in Javascript was nieuw voor mij. Hieronder ga ik een knop uitleggen met code voorbeeld, knop1:

```HTML
<a href="#frontend">Frontend</a>
```
Hierboven staat de knop in HTML die we gaan laten ronddraaien als je erop klikt.


```CSS
/* animatie 1 */
a:nth-of-type(1) {
  position: relative;
}
.rotation{
  animation-name: rotation;
  animation-duration: 1.2s;
  animation-iteration-count: 1;
}
@keyframes rotation{
  0% {
    transform: rotate( 0deg ) scale( 1 );
  }
  100% {
    transform: rotate( 360deg ) scale( 1 );
}
}
```

Hierboven in de CSS selecteer ik deze knop met de nth-of-type, dit doe ik vervolgens ook in de Javascript.
Je geeft het in de CSS de `position:relative` omdat je wilt dat de knop zich relatief van de andere knoppen gaat gedragen.
Ik heb een class rotation gemaakt. Hierin verwijs ik met `animation-name: rotation` naar de keyframe rotation die ik heb gedefinieerd. de animatie mag 1.2 seconden duren, en door `animation-iteration-count: 1;` wordt de keyframe maar 1 keer uitgevoerd.
In de keyframe staat de animatie beschreven die uitgevoerd moet gaan worden. In dit geval gaat deze een rondje draaien. Met scale zou je de knop nog eventueel groter of kleiner kunnen laten worden.


```JS
// eerste button
let interactionRotation = document.querySelector('a:nth-of-type(1)')
interactionRotation.addEventListener('click', rotationRound)
interactionRotation.addEventListener('animationend', rotationRound)
function rotationRound(){
  interactionRotation.classList.toggle('rotation')
}
```
Nu is het tijd voor JavaScript. Zoals je in het eerdere voorbeeld kan zien heb ik de class rotation niet toegevoegd aan de HTML. Dit kan je doen met JavaScript. Eerst maar je een variabele die het HTML element selecteerd waar je de class aan toe wilt voegen: `let interactionRotation = document.querySelector('a:nth-of-type(1)')`. Daarna koppel je hieraan een actie met addEventListener: `interactionRotation.addEventListener('click', rotationRound)`, hier verwijst rotationRound naar de functie die zo heet. Dus door te klikken wordt deze functie in gang gezet. In de functie wordt een CSS class toegevoegd aan de HTML knop. Hierdoor wordt wat we in de CSS hadden geschreven uitgevoerd. Dankzij de animationend wordt aan het eind van de animatie de functie nog eens uitgevoerd die de class weer weghaald uit de HTML. Hierdoor wordt de animatie weer gelijk in gang gezet als je de 2e keer drukt.


Tijdens het bouwen van alle knoppen spiekte ik soms eventjes bij mijn vorige knoppen hun code. Wat ik erg moeilijk vond was om knop 3 als een soort voetbal tegen de muren aan te laten stuiteren. Het is niet helemaal geworden zoals ik het wilde, maar wel een beetje. Ik snap nog niet goed hoe translateY en translateX precies werken in combinatie met rem. Ik snap rem gewoon nog niet zo goed.

```CSS
@keyframes footbal{
  0%   {
    transform:rotate(0deg);
  }
  25%  {
    transform:translateY(20rem) translateX(-26.3rem) rotate(100deg);
  }
  50% {
    transform:translateY(35rem) translateX(26rem) rotate(360deg);
  }
  100% {
    transform:rotate(360deg)
  }
```

## Integreren

Ik heb de code die ik geschreven heb gecommit naar Github, helaas las ik te laat dat je na elk gemaakte user event even moest comitten en pushen. Dit heb ik dus niet gedaan, maar ik heb wel dmv comments heel duidelijk staan welke code bij welke knop hoort.

## Testen

De website staat online op: https://r20222.github.io/fix-the-flow-ui-events/.

Ik heb alles getest of het werkt, en dat is zo.
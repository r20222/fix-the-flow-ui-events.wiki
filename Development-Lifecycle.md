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

## Bouwen

Bij het bouwen heb ik in het begin nog een beetje gespiekt bij het voorbeeld. Ik snapte al hoe toggle een class toevoegd en weghaald in de HTML maar CSS Keyframes waren nog helemaal nieuw voor mij. Ook animationend in Javascript was nieuw voor mij. Hieronder ga ik een knop uitleggen met code voorbeeld, knop1:

```HTML
<a href="#frontend">Frontend</a>
```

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

```JS
// eerste button
let interactionRotation = document.querySelector('a:nth-of-type(1)')
interactionRotation.addEventListener('click', rotationRound)
interactionRotation.addEventListener('animationend', rotationRound)
function rotationRound(){
  interactionRotation.classList.toggle('rotation')
}
```

## Integreren
## Testen
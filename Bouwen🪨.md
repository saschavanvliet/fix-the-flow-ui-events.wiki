# Bouwen ontwerpen algemene uitleg
Implementeer de interactie door /assets/script/main.js en /assets/style/style.css aan te vullen met jouw code. N.B.: Denk telkens na over een nieuwe .class en variabelen namen zodat je eerder gemaakte code niet breekt!

Aanpak
In HTML & CSS
1. Voeg tijdelijk een nieuwe class die de interactie goed beschrijft (bijvoorbeeld bibberen) toe aan een HTML element;
2. Schrijf in CSS de regels om de interactie werkend te maken;
3. Haal de tijdelijke class weer weg uit de HTML.

In JavaScript

1. Bedenk een naam die nog niet in gebruik is en declareer die met let;
2. Selecteer met JavaScript het juiste element uit de DOM met behulp van ```document.querySelector()```;
3. Gebruik in JavaScript ```naam.addEventListener()``` om een event aan een element te koppelen;
4. Gebruik in JavaScript ```naam.classList.toggle()``` om een andere class aan een element toe te voegen.
ProTip: Gebruik bij elke stap console.log() om te controleren of alles werkt zoals je verwacht dat het werkt.


## Ontwerp 1
> Css code 

```css
a:nth-of-type(1) {
  background-color: pink;
} 
a:nth-of-type(1).color {
  background-color: brown;
```
> Javascript code
```js
// Mijn code - button 1
let frontend = document.querySelector('a:nth-of-type(1)')
frontend.addEventListener('click', colorclick)
function colorclick(){
  frontend.classList.toggle('color')
  console.log
}
```
## Ontwerp 2
> Css code
```css
a:nth-of-type(2) {
  display: inline-flex;
  align-items: center;
  background-color: greenyellow;
  transition: 1s .1s ease;
} 
a:nth-of-type(2).groter {
  padding: .4em 5em .4em 5em;
  border-radius: 2em;
  height: 10em;
}
```
> Javascript
```js
// button 2
let design = document.querySelector('a:nth-of-type(2)')
design.addEventListener('click', groterclick)
function groterclick(){
  design.classList.toggle('groter')
}
```
## Ontwerp 3
> Css code
```css
a:nth-of-type(3).turnaround {
  transform: rotate(360deg);
  transition: 1s;
}
```
> Javascript
```js
// button 3
let and = document.querySelector('a:nth-of-type(3)')
and.addEventListener('mousemove', omdraaienouleh)
function omdraaienouleh(){
  and.classList.toggle('turnaround')
}
```

## Ontwerp 4
> Css code

Hier zie je hoe ik de popup heb gestijld die door het implementeren van javascript tevoorschijn komt. Ik heb eerst een div aangemaakt in html met 'popupding' (```<div class="popupding">hoi</div>```) en deze wordt eerst in css op '```display: none```' gezet. Vervolgens komt deze door javascript tevoorschijn door '```display: block```'.
```css
.popupding { 
  display: none; /*eerst is de popup niet te zien*/
  position: fixed;
  color: black;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  border: 1px solid gray;
  background-color: pink;
  padding: 12rem;
  margin: 1rem;
  transition: 0.3s;
  max-width: 18em;
  visibility: visible;
  z-index: 999; /*de popup staat nu voor de andere elementen*/
  border-radius: 2%;
}
.showpopupding { /*nu is de popup wel te zien*/
  display: block;
}
```
> Javascript code

Hier zie je dat ik eerst twee dingen heb opgeroepen aan de hand van een querySelector. Ik pakte eerst de button erbij en vervolgens wilde ik graag de div aanspreken die ik heb aangemaakt in css. Vervolgens zie je dat ik gebruik heb gemaakt van een addEventlistener waarbij ik een klikfunctie op de button/link gezet heb. Daarna maakte ik een function aan die ik 'popupouleh' noemde. Aan de hand van deze functie wilde ik ervoor zorgen dat de popup tevoorschijn kwam. Dit deed ik door een classlist.toggle toe te voegen op de div 'popupding' en hierbij maakte ik een class aan genaamd: showpopupding. Hierdoor komt dus de class showpopupding tevoorschijn wanneer er op de button geklikt wordt. Je moet er dus wel voor zorgen dat je een aparte div aanmaakt op de button, want anders wordt de button zelf veranderd (in plaats van dat je de button gewoon hetzelfde wil houden). Deze fout maakte ik namelijk eerst, want de button veranderde in de popup en verdween in de lijst met buttons.

```js
// button 4
let development = document.querySelector('a:nth-of-type(4)')
let popupding = document.querySelector('div.popupding')
development.addEventListener('click', popupouleh)
function popupouleh(){
  popupding.classList.toggle('showpopupding')
}
```
## Ontwerp 5
> Css code

In css heb ik ervoor gezorgd dat de button naar de rechterkant wordt verplaatst door gebruik te maken van de transform functie. Hierbij heb ik een translate toegevoegd waardoor de button op de x-as met 10 em naar de rechterkant verplaatst wordt.
```css
a:nth-of-type(5).gone {
  transform: translateX(10em)
}
```
> Javascript code

Met Javascript heb ik het voor elkaar gekregen om door een soort hover (mousemove) de button naar rechts te krijgen. Allereerst heb ik de  button via de querySelector aangesproken om vervolgens met een addEventlistener een mousemove toe te voegen. Daarna heb ik een function aangemaakt met de variabele 'gone' en deze variabele heb ik in css zo gestijld dat deze verschoven wordt. De functie die in css is gemaakt wordt na de 'mousemove' dus uitgevoerd. Ten slotte heb ik nog een 'console.log' uitgevoerd om te kijken of de juiste link wordt aangesproken.
```js
// button 5
let sprint5 = document.querySelector('a:nth-of-type(5)')
sprint5.addEventListener('mousemove', weg)
function weg(){
  sprint5.classList.toggle('gone')
  console.log(sprint5)
}
```
## Ontwerp 6
> Css code

Bij deze button wilde ik graag gebruik maken van keyframes. Ik heb deze in mijn code geintegreerd door ze aan te maken aan de hand van percentages. Vervolgens heb ik kleuren toegevoegd en in css heb ik ervoor gezorgd dat de kleuren telkens veranderen als een soort disco.
```css
a:nth-of-type(6) {
  background-color: var(--highlight-primary);
  color: var(--secondary);
}

@keyframes disco {
  0% {
      background-color: pink;
  }
  25% {
      background-color: rgb(244, 78, 78);
  }
  50% {
      background-color: rgb(42, 145, 10);
  }
  75% {
      background-color: rgb(12, 75, 202);
  }
  100% {
      background-color: pink;
  }
}

a:nth-of-type(6).clown {
  animation: disco 0.5s infinite alternate;
  transition: background-color 0.5s ease-out;
}
```
> Javascript code

Om de disco te activeren heb je Javascript nodig. Ik heb de button aangeroepen met de querySelector om vervolgens een event toe te voegen (mousemove) en de functie die ik in css heb gemaakt (de animatie van de disco) wordt geactiveerd door een classlist toggle toe te voegen.
```js
// button 6
let fix = document.querySelector('a:nth-of-type(6)')
fix.addEventListener('mousemove', colorchange)
function colorchange(){
  fix.classList.toggle('clown')
}
```
## Ontwerp 7

## Ontwerp 8

## Ontwerp 9

## Ontwerp 10
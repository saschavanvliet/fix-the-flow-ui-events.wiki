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
<img width="158" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/9eac28ec-fba8-44fb-a116-32316ba53850">
<img width="149" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/ac47dbb1-f2a7-4735-9a07-363c49092ddf">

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
<img width="130" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/aa27bb18-0031-4041-9734-844e2f6acf1f">
<img width="340" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/b50c8d28-eda6-43cb-8968-1feb9b809cea">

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
<img width="76" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/8bdc87c7-4245-4ffc-9b43-d83173a33092">
<img width="71" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/d82cd781-5632-4861-a8f3-980d3a9d9658">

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
<img width="197" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/06622f66-1a54-4960-966d-ed3658b5cc1f">
<img width="370" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/c68fdb91-0f8d-4537-8c35-42f43355910e">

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
<img width="230" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/a87e4428-e7c7-4a17-af8d-a32ffc2baaa1">
<img width="304" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/c8bf3515-34dc-4e4e-8bce-257c30bace85">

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
<img width="91" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/16f73853-d991-4bcd-b962-c2108dda24c8">
<img width="84" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/4afc1365-22e8-47f4-b8f8-95bca85c0465">
<img width="85" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/f1b67315-1a2a-4b26-ac1f-fb2cea66550c">

## Ontwerp 7
> Css code

yuh
```css
a:nth-of-type(7).square {
  cursor:grab;
  color: pink;
    animation-name: square;
    animation-duration: 2s;
  }
  
  @keyframes square{
    50%{
      border-radius: 8px; 
    }
    0%{
      background-color:rgb(244, 78, 78)
    }
    50%{
      background-color: aliceblue;
    }
  } 
```
> Javascript code

yuh
```js
let the = document.querySelector('a:nth-of-type(7)')
the.addEventListener('dblclick', vorm)
function vorm(){
  the.classList.toggle('square')
}
```
<img width="97" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/f1b16fa7-89a2-4858-bbaa-af43e9c27cd3">
<img width="99" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/a0a10e1c-70d4-42ff-b9f4-ceef2d47436e">

## Ontwerp 8
> Css code

yuh
```css
.nobigmama {
  display: none; /*eerst is de popup niet te zien*/
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: var(--secondary);
  color: var(--highlight-primary);
  border: var(--line) solid var(--highlight-primary);
  border-radius: 12%;
  padding: 12rem;
  margin: 1rem;
  transition: 0.3s;
  max-width: 18em;
  visibility: visible;
  z-index: 999; /*de popup staat nu voor de andere elementen*/
  animation-name: nobigmama;
  animation: nobigmama 3s infinite alternate;
  transition: rotate 0.5;
}

@keyframes nobigmama{
  25%{
    transform: rotate(90deg);
  }
  50%{
    transform: rotate(180deg);
  }
  75%{
    transform: rotate(270deg);
  }
  100%{
    transform: rotate(360deg);
  }
}

.bigmama {
  display: block;
}
```
> Javascript code

```js
// button 8
let flow = document.querySelector('a:nth-of-type(8)')
let nobigmama = document.querySelector('div.nobigmama')
flow.addEventListener('click', groteryuh)
function groteryuh(){
  nobigmama.classList.toggle('bigmama')
}
```
<img width="103" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/fa796121-970e-4755-831e-665248d62737">
<img width="488" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/33bad9c2-cb53-48c3-9132-133c1ef9664c">

## Ontwerp 9
> Css code

```<img class="smeagol" src="assets/kisspng-the-lord-of-the-rings-the-fellowship-of-the-ring-lord-of-the-rings-5ac4e445319fa4.9946379215228529332033.png"></img>```


```css
img {
  display: none;
}

.smeagol {
display: none;
position: fixed;
top: 50%;
left: 50%;
transform: translate(-50%,-50%);
z-index: 2;
transition: 1s 1s ease;
}

.smeagolshow {
  display: block;
  position: relative;
  left: 2em;
}
```
> Javascript code

```js
// button 9
let user = document.querySelector('a:nth-of-type(9)')
let smeagol = document.querySelector('.smeagol')
user.addEventListener('mousemove', kiekeboe)
function kiekeboe(){
  smeagol.classList.toggle('smeagolshow')
}
```
<img width="100" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/ab69cf42-d410-4b1f-808c-78fe7a3ac485">
<img width="268" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/7bb1c539-79ee-47be-8254-602d4b3f7927">

## Ontwerp 10
> Css code

```css
a:nth-of-type(10) {
  background-color: yellow;
  color: black;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(200px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.kaaseerst {
  display: none;
}

.kaas1 {
  font-size: 24px;
  font-weight: bold;
  animation: slideIn 1s ease-out; /* 1s is de duur van de animatie */
  color: yellow;
  font-size: 200px;
}
```
> Javascript

```js
// button 10
let interface = document.querySelector('a:nth-of-type(10)')
let kaas1 = document.querySelector('.kaas1')
interface.addEventListener('mouseover', breincelweg)
function breincelweg(){
  kaas1.classList.toggle('kaas1')
}
```
<img width="359" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/1543bae1-9934-4c53-946f-5f96f4e4fc69">
<img width="455" alt="image" src="https://github.com/saschavanvliet/fix-the-flow-ui-events/assets/144007519/eea84727-f4a6-4d82-a11e-d71ffd7ea0d2">

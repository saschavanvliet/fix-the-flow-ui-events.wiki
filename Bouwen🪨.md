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
```css
.popupding { 
  display:none;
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
.showpopupding{
  display: block;
}
```
> Javascript code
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

## Ontwerp 6

## Ontwerp 7

## Ontwerp 8

## Ontwerp 9

## Ontwerp 10
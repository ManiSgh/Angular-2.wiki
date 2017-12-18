**Binding/Transfèrt de données:** 
* son rôle est de synchroniser le template et le Component.
* joue un rôle important dans: la communication entre un modèle et son composant et entre les composants parents et enfants.

Angular prend en charge la liaison de données(binding), un mécanisme permettant de coordonner des parties d'un modèle(template html) avec des parties d'un composant. Ajoutez un balisage de liaison au modèle HTML pour indiquer à Angular comment connecter les deux côtés.

Il existe 4 formes de Data Binding:
* **Interpolation: {{ }}** Ce mécanisme permet de modifier le DOM à partir du modèle, si un changement est intervenu sur une valeur de ce dernier

exemple: 

_**news.component.ts**_

`import { Component } from '@angular/core';`<br>
`@Component({`<br>
    &nbsp;`selector: 'news-app',`<br>
    &nbsp;`templateUrl: 'app/news.component.html',`<br>
    &nbsp;`styleUrls: ['app/news.component.css']`<br>
`})`<br>
`export class NewsComponent { `<br>
  &nbsp;`title = 'Latest News';`<br>
  &nbsp;`city = 'Varanasi';`<br>
  &nbsp;`primeMinister = {`<br>
    &nbsp;`name: {`<br>
	   &nbsp; `fname : 'Narendra',`<br>
           &nbsp; `lname : 'Modi'`<br>
	&nbsp;`},`<br>
	&nbsp;`gender : 'M'`<br>
  &nbsp;`} `<br>
`}` <br>

_**news.component.html**_

`<h1> {{title}} </h1>`<br>
`<p> `<br>
  &nbsp;&nbsp; `The Prime Minister {{primeMinister.gender == 'M'? 'Mr.' : 'Ms.'}}  `<br>   
  &nbsp;&nbsp; `{{primeMinister.name.fname}} {{primeMinister.name.lname}} visited {{city}}.`<br>
`</p>` <br> 

_**Property Binding:**_ [ ] Ce mécanisme permet de valoriser une propriété d'un composant ou d'une directive à partir du modèle, si un changement est intervenu sur une valeur de ce dernier.
il existe 3 types de property binding:
+ Component property binding: lie la propriété du composant parent dans la propriété du composant enfant
+ Element property binding: lie une propriété de composant à une propriété DOM
+ Directive property binding: la liaison d'une propriété de composant ou d'une expression angular est liée à une directive angular comme ngClass et ngStyle

_**Event Binding:**_ ( ) Ce mécanisme permet d'exécuter une fonction portée par un Component suite à un évènement émis par un élément du DOM. exemple: <button (onClick)="confirmer()"></button>

_**Two-way Data Binding:**_ [( )] C'est une combinaison du Property Binding et du Event Binding sous une unique annotation en utilisant la directive ngModel. Dans ce cas là, le component se charge d'impacter le DOM en cas de changement du modèle ET le DOM avertit le Component d'un changement via l'émission d'un évènement.
Un **composant/component** contrôle un patch d'écran appelé une vue.
La logique d'application d'un composant (ce qu'elle fait pour prendre en charge la vue) doit être définit dans une classe. La classe interagit avec la vue via une API de propriétés et de méthodes.

* Un component ne gère que sa vue et ses données. Il n’a pas à modifier les données ou le DOM qui est en dehors de son scope.
* Chaque component a son propre cycle de vie.
* Les components communiquent entre eux via les évènements, il n'y a pas d'interactions directes.

_**Création component:**_

`ng generate component <name>  `
`ou   `
`ng g c <name> `


_**Structure de tous les Components Angular:**_

Exemple: test.component.ts

`import { Component } from '@angular/core';`

`@Component({ `
     `selector: 'app-test',`
     `templateUrl: './test.component.html',`
     `styleUrls: ['./test.component.css']`
`})`
`export class TestComponent implements ngOnInit {`
  `constructor() { }`

  `ngOnInit() {`
  `}`
`}`

**_Plus de détails:_**

import { Component } from '@angular/core';  => charger la classe « Component » du module @angular/core 

@Component  => un décorateur qui permet rajouter du comportement à une classe et ses membres, il ajoute un ensemble de propriétés à class (appComponent)

export Class ... => Une classe qui contrôle l'apparence et le comportement de notre Component. Cette classe est exportée pour pouvoir être utilisée par l'application.


* Une fois notre component instancié, il ne reste plus qu'à l'utiliser directement dans notre page html (ajouter la balise qui contient le nom du component)

* Angular a parsé le DOM HTML et a remplacé la balise <app-root> par le contenu du template de notre @Component


Projection Contenu (ngContent):

parent-component.html

`<app-my-component>`
    `<p>html content here</p>`
`</app-my-component>`

child-component.html

`<div class="container">`
    `<ng-content></ng-content>`
`</div>`


Un **composant/component** contrôle un patch d'écran appelé une vue.
Vous définissez la logique d'application d'un composant (ce qu'elle fait pour prendre en charge la vue) dans une classe. La classe interagit avec la vue via une API de propriétés et de méthodes.

* Un component ne gère que sa vue et ses données. Il n’a pas à modifier les données ou le DOM qui est en dehors de son scope.
* Chaque component a son propre cycle de vie.
* Les components communiquent entre eux via les évènements, il n'y a pas d'interactions directes.

****structure de tous les Components Angular:****

Exemple: **_app.component.ts_**

import { Component } from '@angular/core';

@Component({
     selector: 'app-root',
     templateUrl: './app.component.html',
     styleUrls: ['./app.component.css']
})
export class AppComponent {
     title = 'app';
}

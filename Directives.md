En TypeScript, une directive est une classe à laquelle on applique le décorateur **_@Directive_**

_**Les directives structurelles:**_
* *ngIf:
 permet de supprimer ou de recréer  l'élément courant suivant l'expression passée en paramètre. Si l'expression assignée au ngIf est évaluée à false alors l'élément sera supprimé du DOM, puis l'élément sera recréé si l'expression est évaluée à true. exemple de template utilisant cette directive :

`<div *ngIf="1 > 0"> Afficher la div</div>`

* *ngFor:
ngFor nous permet de créer des listes de présentation de données et des tableaux dans nos modèles
HTML. 

`<li *ngFor="let heroe of HEROES"> {{heroe.name}} </li>`

HEROES = [<br>
{id: 1, name:'Superman'},<br>
{id: 2, name:'Batman'},<br>
{id: 5, name:'BatGirl'},<br>
{id: 3, name:'Robin'},<br>
{id: 4, name:'Flash'}<br>
];

* *ngSwitch:

**NgSwitch** est une directive liée à une expression. NgSwitch est utilisé pour afficher un arbre d'éléments à partir d'un ensemble de nombreux arbres d'éléments en fonction de certaines conditions. Il utilise trois mots clés comme suit:

**ngSwitch**: Nous lions une expression qui renvoie la valeur du commutateur. Il utilise la liaison de propriété.

**ngSwitchCase:** Définit l'élément pour la valeur correspondante.

**ngSwitchDefault:** Définit l'élément par défaut lorsqu'il n'y a pas de correspondance.

`<ul [ngSwitch]="person">`<br>
  `<li *ngSwitchCase="'Mohan'">Hello Mohan</li>`<br>
  `<li *ngSwitchCase="'Sohan'">Hello Sohan</li>`<br>
  `<li *ngSwitchCase="'Vijay'">Hello Vijay</li>`<br>
  `<li *ngSwitchDefault>Bye Bye</li>`<br>
`</ul>`<br>

_**Les attribute directives:**_ <br>

Ces attribute directives se charge de modifier l'apparence de l'élément porteur.<br>
**ngStyle**: ajoute l'attribut style au code html

`<div [ngStyle]="{color:'red'}">Learn Angular</div>`

**ngClass**: ajoute une class au code html

`<p [ngClass]="{ card: true, dark: false, flat: flat }">`

_**Création de notre Directive:**_<br>

**CLI:**<br>
`ng generate directive [name]`

**component.html**<br>

`<p Highlight>contenu html</p>`<br>

**mydirective.directive.ts**<br>

`import {Directive, Renderer2, ElementRef} from '@angular/core';`<br>
`@Directive({`<br>
`selector: '[appMydirective]'`<br>
`})`<br>
`export class MydirectiveDirective {`<br>
`constructor(el: ElementRef, renderer: Renderer2) {`<br>
`renderer.setStyle(el.nativeElement, 'color', 'red');`<br>
`}`<br>
`}`

**app.module.ts:**<br>

`import { MydirectiveDirective } from './mydirective.directive';`<br>

`@NgModule({`<br>
  `declarations: [`<br>
    `MydirectiveDirective`<br>
  `]`<br>

**Détails:**<br>
Dans le constructeur de la classe, nous utilisons deux DOM pour suivre l'élément hôte et lui rendre un style en réglant display:none <br>
**_ElementRef_** est injecté dans le constructeur par Angular afin de récupérer l'élement du DOM dans notre classe. Grace à cette injection, il est possible de modifier le style de l'élement grace à **_Renderer2_**.
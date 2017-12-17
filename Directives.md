En TypeScript, une directive est une classe à laquelle on applique le décorateur **_@Directive_**

_**Les directives structurelles:**_
* *ngIf:
 permet de supprimer ou de recréer  l'élément courant suivant l'expression passée en paramètre. Si l'expression assignée au ngIf est évaluée à false alors l'élément sera supprimé du DOM, puis l'élément sera recréé si l'expression est évaluée à true. exemple de template utilisant cette directive :

`<div *ngIf="1 > 0"> Afficher la div</div>`

* *ngFor:
ngFor nous permet de créer des listes de présentation de données et des tableaux dans nos modèles
HTML. 

`<li *ngFor="let heroe of HEROES"> {{heroe.name}} </li>`

HEROES = [
{id: 1, name:'Superman'},
{id: 2, name:'Batman'},
{id: 5, name:'BatGirl'},
{id: 3, name:'Robin'},
{id: 4, name:'Flash'}
];

* *ngSwitchCase:

`<div [ngSwitch]="value">`<br>
  `<p *ngSwitchCase="5">Value equal 5</p>`<br>
  `<p *ngSwitchCase="10">Value equal 10</p>`<br>
  `<p *ngSwitchCase="15">Value equal 15</p>`<br>
  `<p *ngSwitchDefault>Default value</p>`<br>
`</div>`
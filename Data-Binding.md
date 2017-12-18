**Binding** signifie simplement que vous transférez des données de la classe de composant et que vous
définissez la valeur d'un élément donné dans la vue. Le Binding est “one way”, en ce sens que les
données sont transférées du composant vers la classe.

L'avantage de Binding c’est qu'il vous permet de contrôler les valeurs de propriétés d'élément du
composant et de les modifier chaque fois que cela s'avère nécessaire.

Il existe 3 façons de définir une liaison de propriété en Angular:

`<img src="{{ angularLogo }}">`<br>
`<img [src]="angularLogo">`<br>
`<img bind-src="angularLogo">`<br>
`<button [disabled]="buttonStatus">My Button</button>`<br>
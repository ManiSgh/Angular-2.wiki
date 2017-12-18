**Binding/Transfèrt de données:** synchroniser le template et le Component

Angular prend en charge la liaison de données, un mécanisme permettant de coordonner des parties d'un modèle(template html) avec des parties d'un composant. Ajoutez un balisage de liaison au modèle HTML pour indiquer à Angular comment connecter les deux côtés.

Il existe 3 façons de définir une liaison de propriété en Angular:

`<img src="{{ angularLogo }}">`<br>
`<img [src]="angularLogo">`<br>
`<img bind-src="angularLogo">`<br>
`<button [disabled]="buttonStatus">My Button</button>`<br>
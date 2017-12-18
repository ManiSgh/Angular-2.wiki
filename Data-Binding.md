**Binding/Transfèrt de données:** 
* son rôle est de synchroniser le template et le Component.
* joue un rôle important dans: la communication entre un modèle et son composant et entre les composants parents et enfants.

Angular prend en charge la liaison de données(binding), un mécanisme permettant de coordonner des parties d'un modèle(template html) avec des parties d'un composant. Ajoutez un balisage de liaison au modèle HTML pour indiquer à Angular comment connecter les deux côtés.

Il existe 3 façons de définir une liaison de propriété en Angular:

`<img src="{{ angularLogo }}">`<br>
`<img [src]="angularLogo">`<br>
`<img bind-src="angularLogo">`<br>
`<button [disabled]="buttonStatus">My Button</button>`<br>
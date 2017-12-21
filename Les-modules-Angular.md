Les applications Angular se doivent d'être modulaires, et pour se faire, Angular utilise son propre système de modularité appelé **NgModule**. `import { NgModule } from '@angular/core';`<br>

Une application Angular possède au moins un module, le root module, nommé par convention **AppModule**(app.module.ts: the application root module). Mais bien souvent, elle possède plusieurs modules s'attachant, chacun, à proposer  une fonctionnalité métier, une capacité technique, ou tout ce qui peut rendre votre code clair et modulaire.

_**Le décorateur @NgModule:**_

 Un module Angular se matérialise par une classe portant le décorateur @NgModule. Tout comme le decorator @Component, @NgModule est une fonction qui modifie une classe JavaScript pour y ajouter des méta-données. Ces dernières permettent à Angular de connaitre le rôle de la classe et d'alimenter un certain nombre de propriétés. @NgModule prend en paramètre un unique objet possédant diverses propriétés dont les principales sont :

* declarations: Dans cette propriété, vous devez y déclarer les classes de vue de votre module. Par classes de vue, il faut comprendre components, directives et pipes.

* exports: Cette propriété permet de déclarer le sous-ensemble de déclaration qui sera visible par les autres modules.

* imports: Cette propriété permet de déclarer les modules dont dépend notre module.

* providers: Dans cette propriété, vous devez déclarer les services que vous allez créer dans le cadre de ce module. Ces services contribueront à alimenter la collection globlale des services accessibles par tous les composants de l'application.

* bootstrap: Définit le root component qui contiendra l'ensemble des autres components. Seul le root module peut déclarer cette propriété.

Noté Bien:<br>
 « declarations » pour les choses que vous utilisez dans vos templates : principalement les composants (~ vues : les classes qui affichent les données), mais aussi des directives et les filtres (pipes) ;<br>
« providers » pour les services (~ modèles : les classes récupérant et traitant les données).

Angular CLI crée automatiquement le NgModule, mais la première chose qu’il faut faire dans Angular est de charger le NgModule racine.Un NgModule sert à enregistrer tout ce que vous créez dans Angular.

Noté Bien:

Chaque application qui s'exécute dans un navigateur a besoin de BrowserModule à partir de @ angular / platform-browser. Ainsi, chaque application de ce type inclut BrowserModule dans le tableau imports de sa racine AppModule.

Les modules sont un excellent moyen d'organiser une application et de l'étendre avec les capacités des bibliothèques externes.

De nombreuses bibliothèques Angular sont des modules (tels que FormsModule, HttpModule et RouterModule). De nombreuses bibliothèques tierces sont disponibles en tant que NgModules (telles que Material Design, Ionic, AngularFire2).
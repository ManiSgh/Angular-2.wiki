_**Routage de base:**_<br>

_**app.module.ts**_<br>

`import { RouterModule, Routes } from '@angular/router';`<br>

`const appRoutes: Routes = [`<br>
  `{ path: '', redirectTo: 'dashboard' , pathMatch: 'full'},//index page first page lors de lancemment de site`<br>
  `{ path: 'dashboard', component: DashboardComponent },`<br>
  `{ path: 'login', component: LoginComponent },`<br>
  `{ path: 'inscription', component: InscriptionComponent },`<br>
  `{ path: 'hotels', component: HotelsComponent },`<br>
  `{ path: 'reservations', component: ReservationsComponent},`<br>
 `];`<br>


`@ngModel({`<br>
`imports[`<br>
`RouterModule.forRoot(`<br>
      `appRoutes,`<br>
      `{ enableTracing: true }`<br>
      `)`<br>
`]`<br>
`})`<br>

_**component.html**_<br>

`<ul class="nav navbar-nav">`<br>
        `<li routerLinkActive="active"><a [routerLink]='["dashboard"]'>Dashboard</a></li>`<br>
        `<li routerLinkActive="active"><a [routerLink]='["hotels"]'>Hotels</a></li>`<br>
`</ul>`<br>

_**component.html(principal)**_ <br>

`<router-outlet></router-outlet>`<br>

_**Routes paramétrées:**_

_**app.module.ts**_<br>

`import { RouterModule, Routes } from '@angular/router';`<br>

`const appRoutes: Routes = [`<br>
`...`<br>
  `{ path: 'hotels/:id/:nom', component: HotelsComponent },`<br>
`...`<br>
 `];`<br>

_**component.html**_<br>

`<li routerLinkActive="active"><a [routerLink]='["hotels",1]'>Hotels</a></li>`

_**component.ts:**_  En utilisant les données d'une API<br>

`import { Component, OnInit } from '@angular/core';`<br>
`import { Router, ActivatedRoute, ParamMap } from "@angular/router";`<br>

`export class HotelsComponent implements OnInit {`<br>
`id : string;`<br>
`hotel : any = [];`<br>
  `constructor(private route: ActivatedRoute,` <br>
  `private getHotelById : DashboardServiceService) { }`<br>

  `ngOnInit() {` <br>
    `this.route.params.subscribe( params => this.id = params['id']);`<br>
    `this.getHotelById.getPost(this.id).subscribe(data=>this.hotel=data);`<br>
  `}`<br>

`}`<br>
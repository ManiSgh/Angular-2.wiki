_**Routage de base:**_<br>

_**app.module.ts**_<br>

`import { RouterModule, Routes } from '@angular/router';`<br>

`const appRoutes: Routes = [`<br>
  &nbsp;&nbsp;`{ path: '', redirectTo: 'dashboard' , pathMatch: 'full'},//index page first page lors de lancemment de site`<br>
  &nbsp;&nbsp;`{ path: 'dashboard', component: DashboardComponent },`<br>
  &nbsp;&nbsp;`{ path: 'login', component: LoginComponent },`<br>
  &nbsp;&nbsp;`{ path: 'inscription', component: InscriptionComponent },`<br>
  &nbsp;&nbsp;`{ path: 'hotels', component: HotelsComponent },`<br>
  &nbsp;&nbsp;`{ path: 'reservations', component: ReservationsComponent},`<br>
 `];`<br>


`@ngModel({`<br>
&nbsp;&nbsp;`imports[`<br>
&nbsp;&nbsp;&nbsp;`RouterModule.forRoot(`<br>
   &nbsp;&nbsp;&nbsp;&nbsp;   `appRoutes,`<br>
   &nbsp;&nbsp;&nbsp;&nbsp;   `{ enableTracing: true }`<br>
      &nbsp;&nbsp;&nbsp;`)`<br>
&nbsp;&nbsp;&nbsp;`]`<br>
`})`<br>

_**component.html**_<br>

`<ul class="nav navbar-nav">`<br>
       &nbsp;&nbsp; `<li routerLinkActive="active"><a [routerLink]='["dashboard"]'>Dashboard</a></li>`<br>
       &nbsp;&nbsp; `<li routerLinkActive="active"><a [routerLink]='["hotels"]'>Hotels</a></li>`<br>
`</ul>`<br>

_**component.html(principal)**_ <br>

`<router-outlet></router-outlet>`<br>

_**Routes paramétrées:**_

_**app.module.ts**_<br>

`import { RouterModule, Routes } from '@angular/router';`<br>

`const appRoutes: Routes = [`<br>
&nbsp;&nbsp;&nbsp;`...`<br>
 &nbsp;&nbsp;&nbsp; `{ path: 'hotels/:id/:nom', component: HotelsComponent },`<br>
&nbsp;&nbsp;&nbsp;`...`<br>
&nbsp;&nbsp;&nbsp; `];`<br>

_**component.html**_<br>

`<li routerLinkActive="active"><a [routerLink]='["hotels",1]'>Hotels</a></li>`

_**component.ts:**_  En utilisant les données d'une API<br>

`import { Component, OnInit } from '@angular/core';`<br>
`import { Router, ActivatedRoute, ParamMap } from "@angular/router";`<br>

`export class HotelsComponent implements OnInit {`<br>
&nbsp;&nbsp;&nbsp;`id : string;`<br>
&nbsp;&nbsp;&nbsp;`hotel : any = [];`<br>
 &nbsp;&nbsp;&nbsp; `constructor(private route: ActivatedRoute,` <br>
 &nbsp;&nbsp;&nbsp; `private getHotelById : DashboardServiceService) { }`<br>

  &nbsp;&nbsp;&nbsp;`ngOnInit() {` <br>
   &nbsp;&nbsp;&nbsp;&nbsp; `this.route.params.subscribe( params => this.id = params['id']);`<br>
    &nbsp;&nbsp;&nbsp;&nbsp;`this.getHotelById.getPost(this.id).subscribe(data=>this.hotel=data);`<br>
  &nbsp;&nbsp;&nbsp;`}`<br>

`}`<br>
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
        `<li routerLinkActive="active"><a [routerLink]='["hotels",1]'>Hotels</a></li>`<br>
        `<li routerLinkActive="active"><a [routerLink]='["reservations"]'>Reservations</a></li>`<br>
      `</ul>`
      `<ul class="nav navbar-nav navbar-right">`<br>
        `<li routerLinkActive="active"><a [routerLink]='["inscription"]'>Inscription<span class="sr-only">(current)</span></a></li>`<br>
        `<li routerLinkActive="active"><a [routerLink]='["login"]'>Login</a></li>`<br>
      `</ul>`<br>
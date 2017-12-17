_**Routage de base:**_<br>

app.module.ts

`import { RouterModule, Routes } from '@angular/router';`<br>

`const appRoutes: Routes = [`<br>
  `{ path: '', redirectTo: 'dashboard' , pathMatch: 'full'},//index page first page lors de lancemment de site`<br>
  `{ path: 'dashboard', component: DashboardComponent },`<br>
  `{ path: 'login', component: LoginComponent },`<br>
  `{ path: 'inscription', component: InscriptionComponent },`<br>
  `{ path: 'hotels/:id', component: HotelsComponent },`<br>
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
_**Routage de base:**_<br>

app.module.ts

`import { RouterModule, Routes } from '@angular/router';`<br>

`@ngModel({`<br>
`imports[`<br>
`RouterModule.forRoot(`<br>
      `appRoutes,`<br>
      `{ enableTracing: true }`<br>
      `)`<br>
`]`<br>
`})`<br>
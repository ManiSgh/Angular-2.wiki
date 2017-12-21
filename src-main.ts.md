Le compilateur Angular compile l'application dans le navigateur, puis lance l'application

**// The browser platform with a compiler**<br>
`import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';`<br>

**// The app module**<br>
`import { AppModule } from './app/app.module';`<br>

**// Compile and launch the module**<br>
`platformBrowserDynamic().bootstrapModule(AppModule);`<br>
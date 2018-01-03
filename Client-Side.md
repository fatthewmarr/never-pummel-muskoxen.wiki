## Architecture and Development

**GetIt**'s client-side application is a webapp implemented in Angular. Webpages are structured using HTML, styled using CSS3, and have dynamic behaviors implemented with TypeScript. Npm and webpack are used during development to manage any third-party Angular module dependencies.

View routing between the different views of the application is accomplished with the Router class from the Angular Router package. Route mappings between URL patterns and Angular components are designated in the `app-routing-module.ts` file. Adding new views to the application is accomplished first by generating a new component with the `ng generate component` command (or `ng g c` when using shortcuts) to create the HTML, CSS, and TS files for the new view. The new component's route is registered by adding a route object to the `routes` array in `app-routing-module.ts` with the structure `{ path: 'pathName', component: ClassNameOfComponent }`.

## Technologies Overview
* HTML5
* CSS3
* TypeScript
* Angular
* Angular Material
* Angular BootStrap
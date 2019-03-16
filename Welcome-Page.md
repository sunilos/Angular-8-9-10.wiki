This is the simple most your first custom page that displays your custom welcome message. This page will be accessed by \welcome url.

For each page we create a component in Angular. 

Use following steps to create welcome component:

1. Open command prompt 
1. Go to c:/SOSAngular folder 
1. Run command c:/SOSAngular>ng generate component Welcome  

It will generate welcome component and create following four files:

`c:/SOSAngular/src/app/welcome/welcome.component.css `
`c:/SOSAngular/src/app/welcome/welcome.component.html `
`c:/SOSAngular/src/app/welcome/welcome.component.ts`
`c:/SOSAngular/src/app/welcome/welcome.component.spec.ts `

HTML page welcome.component.html contains html tags to be displayed to user and typescript  welcome.component.ts  contains navigation logic and data. 

As per MVC model you can refer .Html file as View and .ts file as Controller.  Controller contains a class. Class contains attributes and methods. Class attributes are bound with HTML form elements and other tags. Data between View and Controller are carried by class attributes.

Page and Form Events are handled by class methods.

CSS welcome.component.css file contains custom css for welcome page and you are not required to modify welcome.component.spec.ts  generated file.

Make following changes to see welcome page:

[1] Let’s define an attribute in class welcome.component.ts that will contain welcome message.

`export class WelcomeComponent implements OnInit {`
  `message = 'Welcome to SunilOS';`
`}`

[2] Now modify welcome.component.html html page to display attribute message.

`<H1>{{ message }}</H1>`

[3] Now map welcome component with url \welcome so that we can access it from browser. Mapping is done by router module configured in app-routing.module.ts.

`const routes: Routes = [`
  `{`
	`path: 'welcome',`
	`component: WelcomeComponent`
  `}`
`];`

[4] It is all done. Now start your application again and test url http://localhost:4200/welcome from browser.  You should be able to see welcome page.

[5] Replace following text in app.component.html to remove garbage text from main page.

`<font size="8" > {{title}} </font>`
`<hr>`
`<router-outlet></router-outlet>`

See browser after making changes.

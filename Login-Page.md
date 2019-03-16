Login page takes login id and password and authenticate with user. If authentication is successfully done then forward request to Welcome page otherwise displays error message “Invalid id or password”.

![](http://img.sunilos.com/angular6/login.png)

In order to implement login functionality, we are assuming that “admin” login and “admin” password are correct credentials rest all are invalid credentials.

Like welcome component generate login component using following command:

`c:/SOSAngular>ng generate component Login  `

It will generate login component and create following 4 files:

1. c:/SOSAngular/src/app/login/login.component.css
1. c:/SOSAngular/src/app/login/login.component.html
1. c:/SOSAngular/src/app/login/login.component.ts
1. c:/SOSAngular/src/app/login/login.component'.spec.ts

Make following changes to implement login page:

[1] Since view has to submit login id, password and display error message “Invalid Id or Password” thus define three attributes in login component login.component.ts class.

`export class LoginComponent implements OnInit {`

  `userId = 'Enter User ID';`

  `password = '';`

  `message = '';`

  `...`

`}`

Class has to handle Sing-In event to authenticate a user and forward request to welcome page. Request forwarding is done by router object. Router object is injected in class constructor.

`constructor(private router: Router) {}`

Method Signin() is defined for user authentication. Method does authentication and uses router object to forward request to “/welcome” url.  It is assumed that “admin” login and “admin” password are current credential.

`import { Router } from '@angular/router';`

`export class LoginComponent implements OnInit {`

  `...`

  `signIn(){`

    `if(this.userId == 'admin' && this.password =='admin'){`

      `this.router.navigateByUrl('/welcome');`

    `}else{`

      `this.message = 'Invalid login id or password'; `

    `}`

  `}`

`}`

[2] Now create html form in login.component.html page to enter credential. 

`<H1>Login</H1>`

`<p style="color:red" >{{message}}</p>`

`<form >`

  `User ID: <input [(ngModel)]="userId" name="userId" type="text">` 

  `Password: <input [(ngModel)]="password" name="password" type="password">`

  `<button (click)="signIn()">Sign In</button>`

`</form>`

Directive [(ngModel)] is used for two-way data binding with attributes userId and password of class LoginComponent. 

Directive (click) is used to bind on-click event. Method signIn() is called when Sign-In button is clicked.

Directives are provided by inbuild FormsModule. This module will be imported in app.module.ts.  

`import { FormsModule } from '@angular/forms';`

`@NgModule({`

  `declarations: [ ],`

  `imports: [ BrowserModule, FormsModule ]`

[3] Now map login component with url \login so that we can access it from browser. Mapping is done by router module configured in app-routing.module.ts.

`const routes: Routes = [`
  `{`
	`path: 'login',`
	`component: LoginComponent`
  `}`

`];`

[4] It is all done. Now start your application again and test url http://localhost:4200/login from browser.  You should be able to see login page.

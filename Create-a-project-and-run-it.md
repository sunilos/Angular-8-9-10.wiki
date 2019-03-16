Let’s create an application that contains Login and Welcome pages. Login page has HTML form that accepts Login id and password. When you submit Login page credential is authenticated and Welcome page is displayed.
 
![](http://img.sunilos.com/angular6/pages.png)

Angular 6 follows component based architecture. One component is created for one page. Since we have two pages thus two components will be created in the application, one component is created for Login page and second for Welcome page.
Main and default component is provided by Angular called AppComponent, rest all generated components (Welcome and Login) will become sub components of AppComponent.

Let’s go step by step to build your first application.

#Create a project and run it

## [1] Create your first project named ‘SOSAngular’

Angular provides command line tool to create a project and its required folder structure.

Use following steps to create your first project: 

1. Open command prompt 
1. Go to C:> root folder 
1. Create a project using “C:/>ng new SOSAngular” command 

It will generate a template project inside c:/SOSAngular folder.  Inside c:/SOSAngular folder, it will create src/app subfolder which contains application components.
 
* c:/SOSAngular
* c:/SOSAngular/e2e
* c:/SOSAngular/node_modules
* c:/SOSAngular/src
* c:/SOSAngular/src/app
* c:/SOSAngular/src/app
* c:/SOSAngular/src/app
* c:/SOSAngular/src/app/app.component.ts
* c:/SOSAngular/src/app/app.component.html
* c:/SOSAngular/src/app/app.module.ts

For your user interface pages like Welcome, Login, Change Password, My Profile you have to generated components. For one page you will create one component. All generated components are kept in ./src/app folder.

## [2] Run your project

Now your project is ready with default index page.  

You can run your project using following command:

1. Open command prompt 
1. Go to c:/SOSAngular folder 
1. Run command c:/SOSAngular>ng serve -o  

It will start angular server at port number #4200 and make application accessible using http://localhost:4200  from browser.  

Option -o will start your browser and open application from http://localhost:4200 .

If you are able to see following screen then congratulations your first application is working.

![](http://img.sunilos.com/angular6/angpage.png)

## [3] Key components 

Created project contains following key components:

**[1] /src/app/app.module.ts: **

This is the configuration file of entire project. All application elements are imported and configured in this file. It is a TypeScript program. Key application elements are router, providers, components and modules.
It bootstraps root component AppComponent with html page.
All new generated components are automatically imported and configured in this file.

**[2] /src/app/app.component.ts:**

It defines root component of the application.  It displays application main template html page. It contains <router-outlet> tag. This tag is replaced by other application pages as mapped in routing.

**[3]/src/app/app-routing.module.ts:**

It is another module that defines routing. It maps request urls with UI components. It is included in main module class app.module.ts.

**[4] /src/styles.css:**
It contains CSS classes and configuration that is applied to entire application

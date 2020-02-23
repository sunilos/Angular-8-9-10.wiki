# About SOSAngular Repository 

This project contains example code of Angular 6. It depicts how you can generate Angular 6 project and create components and run them.
In this example we have created two components for Welcome and Login page.
1. Welcome page displays welcome message
1. Login page accepts login id and password and authenticate them. After successful authentication login forwards request to Welcome page.

Angular server is started at 4200 default port and accessed from browser using http://localhost:4200 url.

Login and Welcome page are mapped and accessed by following urls:
1. http://localhost:4200/login
1. http://localhost:4200/welcome

# Technologies Used
Angular 6

# Installation and Configuration 

In order to install Angular you need following packages:

* NodeJS : Node.js development environment can be setup in Windows, Mac, Linux and Solaris.
* NPM : Node Package Manager is included in Node.js installation 
* Angular CLI
* IDE for writing code

## Install Node JS

You can download and install node JS from https://nodejs.org

After installation you can verify Node JS installation by opening command prompt and run command:

`C:\test>  node –v `

It will print the version of installed Node environment.

## Install Angular 8

You can run following command to install Angular CLI v 6.0.0.

`npm install @angular/cli -g`

After installation you can check version of Angular by running the following command:

`ng version`

## Bootstrap Integration

This app integrates Bootstrap 4 using following steps

`npm install bootstrap --save`

`import your bootstrap css on src\style.css`

`@import "~bootstrap/dist/css/bootstrap.css";`

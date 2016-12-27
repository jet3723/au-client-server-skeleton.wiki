#Overview
The Application Runner is an Aurelia application used to run the tutorials that have been and will be developed in this tutorial series. The Application Runner demonstrates the basics of Aurelia client routing and building a client UI that demonstrates running various single pages applications. 

The Application Runners goals are these:
- Build an Aurelia application with a left-side navigation bar. 
- Selection of an item in the navigation bar will cause the selected application to run in a content pane.
- Build an Overview application that simply describes the Application Runner. Make this the default page.
- Use the [Client Server Skeleton](https://github.com/jet3723/au-client-server-skeleton) as the second application within the Application Runner.

This is the application that we are going for:
![Application Runner](https://github.com/jet3723/au-client-skeleton/blob/application-runner/doc/apprunner.png)

## Details
The Application Runner is a migration from a single page application into one that will be used to run a number of applications. The starting point for this application is [Client Server Skeleton](https://github.com/jet3723/au-client-server-skeleton). The following documents the steps used in creating the Application Runner.

### Migration Recipe Overview
- Create a module called **cskel** that contains the original client server application.
- Create a module for the Application Runner Overview
- Create a new default application module 
- Add custom css to the **index.html** page.

### Recipe Description
#### Create the CSKel module
I want to continue to run the original client server application within the Application Runner. Currently this application is contained in the files **app.html** and **app.js**. Since I don't want this to be the only application I'm going to rename this module. And I may as well as provide some structure in the project directories as well so lets create a **src/cskel** sub-directory. Move and rename **app.js** to **src/cskel/cskel.js**. Do the same thing with **app.html** making the file **src/cskel/cskel.html**.

Now there are no changes required to the file **src/cskel/cskel.html**. There is only one change that will made to the file **src/cskel/cskel.js**. Rename the class from **App** to **CSkel**. This simply moves the client server skeleton application into a class called **CSKel**. Beyond this the application is exactly the same.

#### Create the Application Runner Overview module
I need a default page/application for the Application Runner. This page will describe the purpose of the Application Runner. This really will be nothing more than some HTML description. However I will go ahead and create the javascript class anyway because later I may want some behavior in the Overview.

Create the files **src/overview.html** and **src/overview.js**. For the file **src/overview.html** I will add the following code:

      <template>
         <h1> Application Runner Overview </h1>
         <p>The Application Runner is another step in creating a rich
           Aurelia Client Server application. The Application Runner adds
           a tutorial selector in a left sidebar navigation pane. A content
           pane is used to display the selected tutorial application. The
           Application Runner demonstrates the ability of Aurelia to 
           manage multiple single page applications.</p>
       
           <p>The Client Server Skeleton application was developed as a stand-alone 
             single page application that demonstrated an Aurelia Client integrated 
             with a Node JS server. The Application Runner's first tutorial is the 
             Application Runner Overview (what you are reading now). The second
             tutorial is the Client Server Skeleton application. What you will notice
             is that beyond a little code re-factoring to make the Client Server application
             fit in the Application Runner, the Client Server application has really not
             been modified.</p>
       
       
           <h3>Tutorial Documentation</h3>
           <ul>
             <li><a href="https://github.com/jet3723/au-client-server-skeleton/wiki/Application-Runner-Tutorial"    target="_blank">Application Runner Tutorial</a></li>
             <li><a href="https://github.com/jet3723/au-client-server-skeleton/wiki/Application-Description" target="_blank">Client Server Skeleton</a></li>
          </ul>
      </template>

For the file **src/overview.js** the code simply defines a class that doesn't do anything.

      // The Overview class that currently doesn't require any behaviors to be defined.
      export class Overview {
        constructor() {
        }
      }


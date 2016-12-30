#Overview
The Application Runner is an Aurelia application used to run the tutorials that have been and will be developed in this tutorial series. The Application Runner demonstrates the basics of Aurelia client routing and building a client UI that demonstrates running various single pages applications. 

The Application Runners goals are these:
- Build an Aurelia application with a left-side navigation bar. 
- Selection of an item in the navigation bar will cause the selected application to run in a content pane.
- Build an Overview application that simply describes the Application Runner. Make this the default page.
- Use the [Client Server Skeleton](https://github.com/jet3723/au-client-server-skeleton) as the second application within the Application Runner.

This is the application that we are going for:
<a name="snapshot"></a>
![Application Runner](https://github.com/jet3723/au-client-skeleton/blob/application-runner/doc/apprunner.png)


## Running Demo
I've just installed a running demo -- hopefully it will run for you: http://138.197.9.105:7000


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


#### Create the Application Runner
Now to the fun stuff! Since I no longer have the files **src/app.html** and **src/app.js** its time to create some new ones. After all this is THE application runner code. This is what is run when a browser loads the file **index.html**. 

Reviewing the look and feel pictured by the (application snapshot)[#snapshot] the following page attributes can be observed. First there is a nice page header that takes up the entire width of the page. Below that there are two columns, one for application navigation (selecting tutorials to run), the second for the content of the running tutorial. Notice how the navigation column and tutorial content sections take up the entire height of the browser window below the header.

The tutorials depicted in the snapshot show the **Overview** tutorial and the **Client Server** tutorial. There is kind of a chicken and egg problem when it comes to describing the application. Since I know what I want the application to look like I could begin by describing the HTML and CSS used to create the page. However, there is some missing information regarding how to determine what applications are available for running. I'm not sure how to represent the applications in the HTML. This information should and does come from the model so I will begin by describing the application model contained in the file **src/app.js**. If I were to recommend a path to follow I would recommend always starting with the model. Once the model is complete then the look and feel issues can be hammered out.

Create the file **src/app.js**. Looking at the snapshot the only data it appears we need from the application is "what applications are available to run" -- as represented by the information in the navigation column. We know that once a user selects an application the running application data will show up in the content column. So the Application Runner isn't providing this information.

Let's start by creating an empty application **src/app.js**.

      export class App {
         constructor() {
         }
      }

Now since this is an Aurelia application I will use the [Aurelia Routing](http://aurelia.io/hub.html#/doc/article/aurelia/router/latest/router-configuration) services to select the application to run based upon user input.

The terminology for this step is "setting up a router".  I want to setup an Aurelia router that knows about my applications (**overview** and **cskel**). It turns out that this is pretty simple to do. Add the following code to **src/app.js**:

        configureRouter(config, router) {
          config.map([
             { route: ['', 'overview'], name: 'overview',       moduleId: 'overview',       nav: true, title: 'Overview'},
             { route: 'cskel', name: 'cskel',  moduleId: 'cskel/cskel',  nav: true, title: 'Client Server'}
          ]);

          // Save the router as this is used to configure the navigation bar in app.html
          this.router = router;
        }

The name of the function **configureRouter** is a well known function that Aurelia will call if a class has this function. The router configuration and router objects are passed as input to the function. The configuration holds a map object that my class will initialize. So I have initialized the map to have two routes, one for the **overview** application and one for the **client server** application. Lastly I keep a reference to the router that was given to the Application class. This will be used by the HTML when trying to understand what objects should be displayed in the navigation column.

To get a more detailed understanding of the router within Aurelia you should review the [Aurelia Routing](http://aurelia.io/hub.html#/doc/article/aurelia/router/latest/router-configuration) documentation.

So the final **src/app.js** file looks like the following:

      export class App {
        constructor() {
        }
      
        // Configure the router to add the Overview application and Client Server Skeleton application.
        configureRouter(config, router) {
          config.map([
            { route: ['', 'overview'], name: 'overview',       moduleId: 'overview',       nav: true, title: 'Overview'},
            { route: 'cskel', name: 'cskel',  moduleId: 'cskel/cskel',  nav: true, title: 'Client Server'}
          ]);
       
          // Save the router as this is used to configure the navigation bar in app.html
          this.router = router;
        }
      }

The Application Runner's model is now complete. Time to create the HTML for the Application Runner.

Create the file **src/app.html**. Above I reviewed the attributes for the Application Runner page. In order to get the layout described I am using [Bootstrap](http://getbootstrap.com/getting-started/). **Bootstrap** provides some great layout and UI capabilities  and I have elected to use them in the Application Runner. You will notice in the file **index.html** that **Bootstrap** CSS,  **Font-Awesome** CSS and **JQuery** javascript are being included in the application. Here is the custom CSS for the Application Runner.

      html, body { 
        height: 100%; 
      }
      
      .arheader {
        background-color: #005580;
      }
      
      .arheader h1 {
        color: white;
        margin-left: 5px;
      }
      
      .arbody {
        margin-top:5px;
        height: 100%;
      }
      
      .arfh {
         height: 95%;
      }

The file **src/app.html** should have the following content added to it. I have added some documentation to highlight the various sections of the HTML. I will describe some specifics down below:

      <template>
        <require from="./styles.css"></require>
        <!-- Combines Bootstrap with custom CSS to get page layout -->
      
        <div class="container-fluid arfh">
          <!-- Using a Bootstrap container and adding full height attributes -->
      
          <div class="row arheader">
            <!-- Add nice page header that displays the title -->
            <h1>Application Runner</h1>
          </div>
       
          <div class="row arbody">
            <!-- Add two columns, one for navigation and one for content -->
            <div class="col-md-3 well arfh">
              <!-- Navigation column is a Bootstrap nav component that takes its content based upon the router -->
              <ul class="nav nav-stacked">
                <li repeat.for="row of router.navigation" class="${row.isActive ? 'active' : ''}">
                  <a href.bind="row.href">${row.title}</a>
                </li>
              </ul>
            </div>
            <div class="col-md-9 well arfh">
              <!-- Content column displays the active page based upon the router selection -->
              <router-view></router-view>
            </div>
          </div>
        </div>
      </template>


A word about the CSS being used. Most of it is **Bootstrap** for creating a nice layout. However there are some CSS classes that begin with the letters **ar**. This specifies some custom Application Runner CSS contained in the file **src/styles.css**. The CSS class that allows the column height to stretch full height called **arfh**. There is some additional custom CSS for the page header that gives it a bit of color and creates nice white text in the label. The **arbody** class offsets the body from the header by 5 pixels. 

Beyond there are two other sets of code of significance. The first is how the navigation column is built. Look at this code:
              
      <div class="col-md-3 well arfh">
        <!-- Navigation column is a Bootstrap nav component that takes its content based upon the router -->
        <ul class="nav nav-stacked">
          <li repeat.for="row of router.navigation" class="${row.isActive ? 'active' : ''}">
            <a href.bind="row.href">${row.title}</a>
          </li>
        </ul>
      </div>

Let's start in the inner part first. There is an HTML list item being created within an unordered list. The CSS class of the unordered list indicates the item will be some sort of navigation item and it will be stacked. Turns out this means vertical stacking. So I should end up with list items vertically stacked and all of this will be in a column. 

Now the list items are being created by iterating through a router.navigation object. Remember that the model saved a reference to the Router and this is the very same object being used in this iteration. The iteration is an Aurelia construct called **repeat.for** and in this case it is on navigation items contained within the **router**. The iteration references these navigation items as **row**. So the CSS for the list item will make the list item active if the row is active. Lastly the application that will run is referenced by the navigation item's href object. The name of the navigation item in the navigation column is the title of the navigation item.

So, this code runs and a navigation bar is created in the navigation column. The items are vertically stacked. When a user selects one of the items the application referenced by the **href** will run. But where does the application page show up?

Look at the following code:
            <div class="col-md-9 well arfh">
              <!-- Content column displays the active page based upon the router selection -->
              <router-view></router-view>
            </div>

This code defines a column into which is placed a router view. What is a router view? A router view is the HTML and CSS generated when a page within the router is activated. So in this case the router view will be either the **overview** or **clientserver** application HTML and CSS. And it will be displayed in a column to the right of the navigation column.


## Summary
Now I have an Application Runner. I think it is easy to see how this will easily be extended by adding additional Aurelia Client modules and adding them to the Application Runner router. These applications can do just about anything including interacting with a backend service. Aurelia is an incredibly rich framework and I have barely scratched the surface of what is possible. Hopefully additional tutorials will probe the depths even further.

## References
Here is a [youtube video](https://www.youtube.com/watch?v=NtB1caiNvaU) that appears to be a live code of the official [Aurelia Skeleton App](https://github.com/aurelia/skeleton-navigation).
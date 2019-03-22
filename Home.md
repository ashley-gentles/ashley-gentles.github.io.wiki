Welcome to the TransitMaps wiki!
Activity Log:
### March 22 (weekly meeting w/ Prof Wong)
Even though app instances do not share data, they can share a common database, so for now we'll try integrating a database into the application. 
For changes to the use case diagram: separate data management system into data acquisition and data retrieval use cases.

### March 10 - 16 
Building a quick shiny app just to get familiar with R-based applications. Following the tutorial [here](http://shiny.rstudio.com/tutorial/written-tutorial/lesson5/).
Shiny apps have two parts: a UI function, which controls the look and behavior of the user interface, and a server function, which is responsible for all of the application's data processing. The examples on the Shiny home page are pretty straight forward scripts, but I anticipate having several pieces to my project, and a lot of interaction between UI and server side behaviors. Given this setup, **how do I make a more complex application?**
**Shiny modules** can be used to break Shiny apps into more modular pieces. According to [this tutorial](https://shiny.rstudio.com/articles/modules.html), Shiny modules are scripts composed of UI and server logic, and can represent input, output, or both. The process of building a module is similar to building an app, however, they can't be run by themselves. Before I write any code, I think I'm gonna have to map my use cases into modules. 
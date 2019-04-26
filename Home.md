Welcome to the TransitMaps wiki!

[POSTER](https://docs.google.com/presentation/d/1PAJn3t6FFFgNGKcUE73Ju4Q3Pyr4zp-yupOvuB5gRig/edit?usp=sharing)
Activity Log:
### April 12 
Code:
Features: are all of the outlined features there?
Architecture: Does the architecture look the way that you planned it to? It's possible that you might be mid-process by the end of the timeline, so the architecture might not be reflected.

Documentation:
User manual: is the documentation comprehensive for a user (non-engineer)?
Find a layperson, see if they can understand the documentation.
Internal Documentation:
Architecture manual - documentation to help someone understand what the application is, how it works, why design choices were made
Find a second opinion: am I articulating my choices in a way that someone else can understand?

User Testing:
Find appropriate users: this project doesn't really require prior knowledge. Testing with a cs major vs a philosophy major yields very different results
Be careful about biasing user:
Ex: be careful about how much you're coaching the user. Try not to tell them exactly what to do at every step of the way. Hand them the manual, then give them a task, and let them attempt it.

TEST WITH AN OLDER PERSON.

Take some time, do some planning:
Will you have time do everything? probably not.
Decide what is enough for each feature (documentation included)

Next week: **focus on documentation**
Documentation drives development. Ground yourself.

### March 29 (no meeting)
Wrote a really short script to download a zipped GTFS feed and plot the basic stats that tidytransit can calculate.
Some observations:
* Small feeds, like Fort Collins, Colorado, are only 14 Mb large and download in a few seconds. Houston is much larger, at 144.3 Mb, and the time it takes to download the feed is noticeably longer. 
* I was able to plot the Houston feed on a map with very little issue, however, the data for Fort Collins is not formatted in a way that is compatible with the default processing function. I'm not exactly sure what the error means, but I assume this means I'll have to do some preprocessing steps for some feeds before they can be used. 

After I tested out this script, I tried to transfer my work to a Shiny App that I could deploy locally on my computer. 
I immediately ran into an issue here: read_gtfs, the function used to download a GTFS feed from a URL and store it as an R data object, is failing when it attempts to unzip a file stored in a temporary directory. Some questions I have after  encountering this error:

* Should my first priority be developing a local or remote storage system (cache control)?
* Maybe this problem is a result of my project being stored in a Git folder on my machine? I made a copy of the project in a folder outside my Git repo and I could successfully generate and display a plot.
Other notes: 
The plots are static, on a white background. I want the maps to be interactive, like something the user can scroll around. The GTFS data objects include shape data and latitude and longitude positions, so later I'll work on layering this on top of map graphics.

Goals for the upcoming week (4/1 - 4/5) :
* Create UI and data management modules
* * For UI, try to run through the process of searching for a city
* * For data management, draft process of downloading and storing a GTFS feed; decide what kind of storage is necessary for app.


### March 22 (weekly meeting w/ Prof Wong)
Even though app instances do not share data, they can share a common database, so for now we'll try integrating a database into the application. 
For changes to the use case diagram: separate data management system into data acquisition and data retrieval use cases.

### March 10 - 16 
Building a quick shiny app just to get familiar with R-based applications. Following the tutorial [here](http://shiny.rstudio.com/tutorial/written-tutorial/lesson5/).
Shiny apps have two parts: a UI function, which controls the look and behavior of the user interface, and a server function, which is responsible for all of the application's data processing. The examples on the Shiny home page are pretty straight forward scripts, but I anticipate having several pieces to my project, and a lot of interaction between UI and server side behaviors. Given this setup, **how do I make a more complex application?**
**Shiny modules** can be used to break Shiny apps into more modular pieces. According to [this tutorial](https://shiny.rstudio.com/articles/modules.html), Shiny modules are scripts composed of UI and server logic, and can represent input, output, or both. The process of building a module is similar to building an app, however, they can't be run by themselves. Before I write any code, I think I'm gonna have to map my use cases into modules. 
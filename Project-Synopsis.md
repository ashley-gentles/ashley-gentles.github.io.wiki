I am building an application that maps the frequency of public transportation services. This application will be a tool for data exploration. It's purpose is not to analyze the data, but to lay it out visually and invite people to ask new questions that numbers and text alone might not prompt. Maps illustrate patterns, and they help viewers make connections between the data on display and their personal experiences. 
I chose to map frequency and headway data because it is generally very easy to access. Most  transit agencies publish information about their routes and schedules online, and some tools for deriving frequency and headway data from this information already exist. Visualizing this characteristic will help to summarize whether service is available to riders when they need it, and how much time they’ll spend waiting to travel to their destinations. Transit frequency is one of the primary aspects of transit which determines whether a public transportation system can actually meet the needs of a community. 

### Use Cases:

Users will be able to:
* Select a US city to explore, provided that the city has data available
* Generate frequency and headway maps 
* * Users may generate a map that displays the average frequency or headway across all routes for a given time period, similar to the example from LINK Houston’s frequency map above
* * Users may generate a map that displays all routes that meet the user’s criteria for day of week, time of day, frequency and headway
* * i.e “Select all routes with a maximum headway of 12 minutes between 6am and 9am, Monday through Friday”

### Desired Outcomes:
Although there are tools already available that can generate frequency maps from GTFS data, it is difficult to use them without prior knowledge of the software that they are based on. I envision this tool and the resulting maps as something that will enable transit planners, advocates, and riders explain, explore and understand the public transportation systems that serve their communities.  The application should present information in a way that is engaging and useful to end users without technical experience.

### Data:
This project will rely on General Transit Feed Specification (GTFS) data to calculate headway and frequency information. GTFS is a data format used to publish public transportation schedules and relevant geographic information. It details stop locations, transit routes, trip details, and other information in a collection of files. Although agencies can add information, each GTFS feed is required to at least have files for stops, routes, trips, and stop times.

Any transit agency can create and publish a GTFS feed for their service. A list of publicly available feeds can be found on Google's Transit API website. The data for this project will be acquired through TransitFeeds, which compiles GTFS feeds from transit agencies all over the world, and makes the data accessible for direct download through their site, or via their API.

### Software Resources:
I've found two freely available programming libraries that can be used to derive headway and frequency data from a GTFS feed. I'll probably build my web application on top of one of these resources.

* ArcGIS and the BetterBusBuffers Tool
* * ArcGIS is a software program used to create maps and manipulate spatial data. BetterBusBuffers is a tool that can be added to ArcGIS. It allows users to map the frequency of public transit based on GTFS Feeds. 

* R and the tidytransit Package:
* * R is a programming language typically used for statistical modeling. tidytransit is a library, or an extension of R 's built in features, which processes GTFS feeds and generates data tables and maps. In addition to data already contained in the feed, tidytransit also calculates frequency and headway values per bus route and  per bus stop. 

Description of planned activities to implement (including assessment and ensuring sustainability or path for next steps)

### Deliverables:
* Documentation: Documentation is a critical piece of any software based project. It ensures that users will be able to use the application effectively, and it ensures that the project development will be sustainable. Documentation includes a user manual, along with justifications for design decisions, and explanations for problems encountered and existing bugs. To make the documentation easier to maintain, I will keep a project Wiki page updated with notes on my progress for each week.
* User Manual: Describes what the application does. Includes instructions on how to access and use the application, including potential errors users may encounter. 
* Developer Documentation: Detailed description of application design, and instructions on how other developers can contribute to the application source code.
* Application: At the end of the semester, I aim to have a web application that meets the basic requirements outlined by the use cases. The application code will be publicly available on Github, an open source code repository. This means that anyone can see and contribute to the project if they choose.

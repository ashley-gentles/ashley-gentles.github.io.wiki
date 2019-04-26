[Asessment Plan](https://www.evernote.com/shard/s374/sh/75f02519-826c-4e2c-b8e0-551cd90d054f/787381455dd6b460429ebc4bf142ca11)

User Manual:  
Objective:
     The goal of this tool is to identify regions of a city where 'frequent' public transit is available. Frequency describes how often buses pass by the stops on their routes,  and it determines how much time passengers spend waiting to get to their destination. This application analyzes the schedule of each bus route,  then visualizes the frequency information on a map.   
How-to
Applications / example narratives  
Limitations / Bugs  
Glossary  


Hours of Service: Describes the days of the week and hours of the day that a particular bus route is in service. 
Frequency: The number of times a bus stops at a station along its route within an hour.  
Transit Feed: collection of data describing all of a transit agency's services.
This includes:

    Bus stops
    Bus routes (collection of stops) 
    Schedules (when bus on route arrives at a stop) 

Transit Agency: Organization that provides public transportation services to a region. An agency can serve multiple cities at a time,  and a city may be served by multiple agencies.
Wait time: also called headway, wait time describes the average amount of time that transit riders will spend waiting for a bus to arrive at their stop on a route. 


Developer Guide:

    Objective
    The goal of this tool is to identify regions of a city where 'frequent' transit is available.
    Use Case
    System Architecture
    The tool is a Shiny application, built using R. Currently, it's being hosted for free on the Shiny App server
    Tools & Packages
    tidytransit is an R package for analyzing transit feeds.
    dplyr: easy data manipulation in R
    Modules
    Transit Feed overview
    The General Transit Feed Specification (GTFS) is a data specification that allows public transit agencies to publish their transit data in a format that can be consumed by a wide variety of software applications. Today, the GTFS data format is used by thousands of public transport providers. - from GTS.org
    Analysis
    Bugs and limitations
    Software Testing
    User Testing
    * Method
    * Results
    * Recommendations
    Update Log
    Glossary
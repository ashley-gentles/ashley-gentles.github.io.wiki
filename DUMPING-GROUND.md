Tutorials, important info, other relevant links.

* [Logging errors/ debugging Shiny applications](https://shiny.rstudio.com/articles/debugging.html)
* [Caching / shared data between Shiny app instances](https://shiny.rstudio.com/articles/persistent-data-storage.html)
* [Working with spatial data in R](https://geocompr.robinlovelace.net/adv-map.html)`
* [Shiny + Leaflet (mapping library)](https://rstudio.github.io/leaflet/shiny.html)
* [Shiny + Leaflet blog tutorial](https://www.datascience.com/blog/beginners-guide-to-shiny-and-leaflet-for-interactive-mapping)
* [Licensing ](https://choosealicense.com/licenses/mit/)

Notes from [Shiny general info](http://shiny.rstudio.com/articles/shinyapps.html)
* It is possible to have more than one instance of an application. This situation means that multiple instances of an application do not share a local filesystem. A file written to one instance will not be available to another instance.
* You can use the rsconnect::showLogs() function to show the log messages of a deployed application. 

Basic things, like downloading and extracting a transit feed:
[download a file](https://www.rdocumentation.org/packages/utils/versions/3.5.2/topics/download.file)

R + GTFS short [tutorial](https://www.dfsnow.me/post/r-gtfs-feeds/)

Caching / persistent data storage-> must be done using external service, not native on shinyapps.io servers.
[Caching Notes](https://shiny.rstudio.com/articles/persistent-data-storage.html)

Goals: organize project repo + good documentation, with example [here](https://github.com/daattali/ddpcr)
https://shiny.rstudio.com/articles/plot-caching.html

[explanation of trips in GTFS feeds](https://stackoverflow.com/questions/29759088/draw-routes-with-leaflet-from-gtfs-data)
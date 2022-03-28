Quick guide on how we support multiple versions of Revit (2018-2022) for our plugins.

1. We always store the required Revit dlls in our repo's so we are not reliant on having Revit installed to build the project.
![dlls](https://user-images.githubusercontent.com/5763450/160452795-9555eeed-a9ba-4867-a709-b0e5ecdcfe00.png) 

2. The demo solution is split into 3 project

![image](https://user-images.githubusercontent.com/5763450/160454856-b778da49-336f-414a-a7be-87401733e360.png)


* HBRevit2022CompatabilityDemo this would contain all the logic for you plugin. In this case it just has a single method with 4 examples of different items that have been depreciated in the Revit 2022 API. This project by default references the Revit 2022 Dll's
* HbToolbar.Common Here we seperate out all our helper classes that are common between all our projects such as the classes we use to handle depreciated items. You do not have to mirror this in your project. The classes shown could be incorporated into the main project. 





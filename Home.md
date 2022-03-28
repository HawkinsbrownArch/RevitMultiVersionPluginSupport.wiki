Quick guide on how we support multiple versions of Revit (2018-2022) for our plugins.

1. We always store the required Revit dlls in our repo's so we are not reliant on having Revit installed to build the project. These dlls are referenced into the projects as shown below.

![dlls](https://user-images.githubusercontent.com/5763450/160452795-9555eeed-a9ba-4867-a709-b0e5ecdcfe00.png) 

2. The demo solution is split into 3 project which also breaks down the workflow into 3 clear steps.

![image](https://user-images.githubusercontent.com/5763450/160454856-b778da49-336f-414a-a7be-87401733e360.png)


* HBRevit2022CompatabilityDemo this would contain all the logic for you plugin. In this case it just has a single method with 4 examples of depreciated items including how unit convertion has changed with the introduction of ForgeTypeId. sd

![image](https://user-images.githubusercontent.com/5763450/160479715-8fc3c518-32c8-44e0-8476-97346d40b7f3.png)
 

* HbToolbar.Common contains all our helper classes that are common between all our projects. For this example it only contains the classes that handles depreciated items. 
Onstart up the RevitVersionNumber propeerty is set with the version number of Revit. if this version is lower than version the item was depreciated in, in this case Revit 2022. If it is the method ToDecimalFeetCompatibility is called from the 3rd project HbToolbar.Compatibility (See next step)
Otherwise the ToForgeDecimalFeet method is called which uses the ForgeTypeId from the 2022 API

These two projects reference the Revit 2022 dlls by default


![image](https://user-images.githubusercontent.com/5763450/160480371-7a7c1a3b-c2d9-4b0e-9cb1-f2de1801c8e2.png)


 You do not have to this setup these classes could be located in the main project.

* The third project HbToolbar.Compatibility references the Revit 2019 dlls and only contains classes for the depreciated items. This approach allows for the solution to build as the depreciated items are isolated in this single project.

![image](https://user-images.githubusercontent.com/5763450/160484526-78e7bf12-8367-4c29-aa79-cd46225843fd.png)



1. To allow you to easily check if you are using any new methods in the Revit 2022 API that do not exist in previous version. We have created 2 solution configurations called Debug2019 and Debug2022.






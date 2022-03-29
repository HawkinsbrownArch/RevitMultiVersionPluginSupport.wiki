Quick guide on how we support multiple versions of Revit (2018-2022) for our plugins. There are lots of documented ways to do this including from
[Speckle](https://speckle.systems/blog/automated-releases-speckle-revit-cef-sharp/) & [Matterlab](https://www.matterlab.co/post/multiversion-revit-plugins-explained). We went with this approach firstly because it allowed for minimal changes to a code base that has grown over 4 years as we have skilled up, secondly because this approach does not require a new build for each version of Revit you support. 

https://www.matterlab.co/post/multiversion-revit-plugins-explained
https://speckle.systems/blog/automated-releases-speckle-revit-cef-sharp/

1. We always store the required Revit dlls in our repo's so we are not reliant on having Revit installed to build the project. These dlls are referenced into the projects as shown below.

![dlls](https://user-images.githubusercontent.com/5763450/160452795-9555eeed-a9ba-4867-a709-b0e5ecdcfe00.png) 

2. The demo solution is split into 3 project which also breaks down the workflow into 3 clear steps.

![image](https://user-images.githubusercontent.com/5763450/160454856-b778da49-336f-414a-a7be-87401733e360.png)


* HBRevit2022CompatabilityDemo this would contain all the logic for you plugin. In this case it just has a single method with 4 examples of depreciated items including how unit convertion has changed with the introduction of ForgeTypeId. 

![image](https://user-images.githubusercontent.com/5763450/160479715-8fc3c518-32c8-44e0-8476-97346d40b7f3.png)
 

* HbToolbar.Common contains all our helper classes that are common between all our projects. For this example it only contains the classes that handles depreciated items. 
Onstart up the RevitVersionNumber propeerty is set with the version number of Revit. if this version is lower than version the item was depreciated in, in this case Revit 2022. If it is the method ToDecimalFeetCompatibility is called from the 3rd project HbToolbar.Compatibility (See next step)
Otherwise the ToForgeDecimalFeet method is called which uses the ForgeTypeId from the 2022 API

These two projects reference the Revit 2022 dlls by default


![image](https://user-images.githubusercontent.com/5763450/160480371-7a7c1a3b-c2d9-4b0e-9cb1-f2de1801c8e2.png)


 You do not have to this setup these classes could be located in the main project.

* The third project HbToolbar.Compatibility references the Revit 2019 dlls and only contains classes for the depreciated items. This approach allows for the solution to build as the depreciated items are isolated in this single project.

![image](https://user-images.githubusercontent.com/5763450/160484526-78e7bf12-8367-4c29-aa79-cd46225843fd.png)



1. To allow you to easily check if you are using any new methods in the Revit 2022 API. We have created 2 new solution configurations in this example called Debug2019 & Debug 2022. You can have one for each Version of Revit you support.


![config](https://user-images.githubusercontent.com/5763450/160564400-6a301572-6d3d-4367-9e4b-2abc969de096.gif)

1. In the CsProj for HBRevit2022CompatabilityDemo & HbToolbar.Common we have some logic to control which Revit dll's are referenced depending on which solution configuration has been selected. This isnt added to the HbToolbar.Compatibility project as always references the 2019 legacy dll's.

![csproj](https://user-images.githubusercontent.com/5763450/160564589-74e17813-1d1f-437f-aace-1e58374bc167.png)

This way when switching between the configs you can quickly identify with methods you are using are new in 2022 or which have been depreciated. Note that with this approach you will only ever build from the Debug2022 or release config. the Debug2019 config is only used to identify new and obsolete items as shown in the gif. and build helper methods to handle this as we have shown above.

![config1](https://user-images.githubusercontent.com/5763450/160568678-618ba73a-6d0f-4c41-9e46-e8d785e49189.gif)


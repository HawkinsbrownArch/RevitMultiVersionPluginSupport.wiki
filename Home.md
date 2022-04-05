Quick guide on how we support multiple versions of Revit (2018-2022) for our plugins. There are lots of documented ways to do this including from
[Speckle](https://speckle.systems/blog/automated-releases-speckle-revit-cef-sharp/) & [Matterlab](https://www.matterlab.co/post/multiversion-revit-plugins-explained). We went with this approach firstly because it allowed for minimal changes to a code base that has grown over 4 years as we have skilled up. Secondly this approach allows us to support all Revit version from a single build dll instead of having to build different dlls for each version of Revit. 

Please note that this is a repo of only the infrastructure required to support multiple versions of Revit and is not a buildable Revit addin. When I have more time I will look to update it be a buildable project.

## Steps

* We always store the required Revit dlls in our repo's so we are not reliant on having Revit installed to build the project. These dlls are referenced into the projects as described in the steps below.

![dlls](https://user-images.githubusercontent.com/5763450/160452795-9555eeed-a9ba-4867-a709-b0e5ecdcfe00.png) 

* The demo solution is split into 3 project.

![image](https://user-images.githubusercontent.com/5763450/160454856-b778da49-336f-414a-a7be-87401733e360.png)


* HBRevit2022CompatabilityDemo this would contain all the logic for you plugin and by default references the dlls for the latest version of Revit you support. In this case it just has a dummy method with 4 examples of how we handle depreciated items such as how unit conversion has changed in Revit with the introduction of ForgeTypeId. 

For example if we want to convert mm to decimal feet we call the TodecimalFeet method in the UnitConversion class which is found in HbToolbar.Common.



![image](https://user-images.githubusercontent.com/5763450/160479715-8fc3c518-32c8-44e0-8476-97346d40b7f3.png)
 

* HbToolbar.Common contains all our helper classes that are common between all our projects. For this example it only contains the classes that handles depreciated items. It also references the dlls for the latest version of Revit you support.

On start up of Revit the RevitVersionNumber property would be set with the version number of the open Revit session e.g 2019. 
If this version number is lower than the main version of Revit you support in this case 2022, then ToDecimalFeetCompatibility is called from the 3rd project HbToolbar.Compatibility (See next step)
Otherwise ToForgeDecimalFeet is called which uses the ForgeTypeId from the 2022 API

You do not have to separate your helper classes into a separate project like we have with HbToolbar.Common. They could be located within your main project. 

![image](https://user-images.githubusercontent.com/5763450/160480371-7a7c1a3b-c2d9-4b0e-9cb1-f2de1801c8e2.png)





* The third project HbToolbar.Compatibility references the Revit 2019 dlls and only contains classes and methods for the depreciated items. This project and these methods are only utilized when running the Revit addin from a older version of Revit. 

![image](https://user-images.githubusercontent.com/5763450/160484526-78e7bf12-8367-4c29-aa79-cd46225843fd.png)



* To allow you to easily check if you are using any new methods in the Revit 2022 API. We have created 2 new solution configurations in this example called Debug2019 & Debug2022. You can have one for each Version of Revit you support.


![config](https://user-images.githubusercontent.com/5763450/160564400-6a301572-6d3d-4367-9e4b-2abc969de096.gif)

* In the CsProj for HBRevit2022CompatabilityDemo & HbToolbar.Common we have some logic to control which Revit dll's are referenced depending on which solution configuration has been selected. This isn't added to the HbToolbar.Compatibility project as always references the 2019 legacy dll's.

![csproj](https://user-images.githubusercontent.com/5763450/160564589-74e17813-1d1f-437f-aace-1e58374bc167.png)

This way when switching between the configs you can quickly identify if any methods you are using are new in 2022 or if any have been depreciated. Note that with this approach you will only build from the Debug2022 or release config. the Debug2019 config is only used to identify new and obsolete items as shown in the gif. and build helper methods to handle this as we have shown above.

![config1](https://user-images.githubusercontent.com/5763450/160568678-618ba73a-6d0f-4c41-9e46-e8d785e49189.gif)


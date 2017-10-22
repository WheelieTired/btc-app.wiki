# iOS
## Permissions needed: 
*** Note that Itunes Connect and Developer are 2 separate accounts and need to be created separately**

	1. Itunes Connect - App Manager (Developer may be sufficient) 

 	2.Developer.apple.com - Admin
 		* This is needed in order to create the distribution certificates. Once the certificate is created the permission may be able to be bumped down to developer


# Process
1. In Xcode, select preferences and add your appleID  to the project.
1. In the project settings, make sure that the build number is set to the next increment of the builds
1. The current build number can be found on iTunes connect by clicking MyApps -> Bicycle Touring Companion -> Activity 
1. In the project settings, under signing, select the Adventure Cycling Association Team and allow automatic builds
1. Note that the Adventure Cycling Association Team will not be available if the proper permissions have not been established in the previous steps. 
1. In the upper left corner, make sure that the device type is set to “Generic iOS Device”
1. Select Product-> Archive
1. From the Archive page, select the build you just created and click export
1. Select Ad Hoc and leave all other settings the same
1. Note that this step will not work if you do not have the proper permissions
1. Save the build somewhere and remember where you saved it. 
1. Select XCode-> Developer Tools -> Application Loader
1. Select the btc.ica file from the directory you saved to 
1. Follow the prompts ignoring any warnings, the build should be uploaded to iTunes connect


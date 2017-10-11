This is the wiki page for lab assignment 7! 

Link to repo is [here!](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/tree/master/Lab7/Lab7)

**Extension of Lab 6 w/ Cordova**

This is an extension of the previous lab assignment. I have added the Cordova Image Viewer plugin. The image viewer takes in a url of an image and displays the image. My UI from the previous app has been extended to allow for the user to enter an image url into a text box and click on a 'view image button' to view the image. This is combined with the previous app, which lets the user run a knowledge search query using the google knowledge search api, once a query is ran, the search produces a list of matching results. The user can then click on the search results and produce a secondary set of search results from the google Custom Search API which searches a limited number of sites for the keyword that they click on, such as facebook, reddit, twitter, etc.  

To run the app just clone the repository and install all of the dependencies for the project, then type 'ionic serve' in your command line in the project folder. This will display the app in a browser, however ionic serve does not display cordova plugins therefore you must run this using a supported cordova platform to see all of the features.

To view an Emulated Android version, type 'ionic cordova emulate' and then 'android' to emulate it on an android device. 

The android emulation requires for the user to have an Android SDK present on their system, as well as Java 1.8 and Gradle, and the windows PATHs must be set to their respective locations or a build error might occur. 

This is what the app will look like when opened in a browser:

![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab7/Lab7/screenshots/image_01.png)

This is what the app will look like when run on an Android Device:

![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab7/Lab7/screenshots/image_02.png)

When the user has a valid image url in the text box and clicks on 'view image', the app will display the iamge: 

![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab7/Lab7/screenshots/image_03.png)


The rest of the app is as before, where the user can look-up a term in the google knowledge base, and click on that term to have a sub-search ran on a custom search engine, which displays references to the term from twitter, facebook, reddit and a few other sites:

![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab7/Lab7/screenshots/image_04.png)
![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab7/Lab7/screenshots/image_05.png)
![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab7/Lab7/screenshots/image_06.png)


The YSlow plugin showed that my site had a grade of B:

![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab7/Lab7/screenshots/image_07.png)

Most of the grades were A's, but there were 3 F's which I looked at in more detail, and some of the things it complained about were actually set-up by the ionic project initially. Things like placing css files in headers is not a viable thing to do because this app gets compiled, so all the CSS files are separate until it gets built, which makes it much easier to develope and and edit the app than having a mix of html-css-script files where everything is in one file. 

![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab7/Lab7/screenshots/image_08.png)
![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab7/Lab7/screenshots/image_09.png)
![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab7/Lab7/screenshots/image_10.png)
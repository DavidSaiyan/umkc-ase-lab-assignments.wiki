This is the Lab 8 Wiki

# **Node JS API and Angular UI Project**

[Link to the repository!](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/tree/master/Lab8)

This project is a 2 part project and contains an API piece and a UI piece. When navigating to the 'Node' and 'UI' folder you must first run the command 'npm install' to install dependencies, then you can run the projects.

To run the node project please move to the folder called 'Node' and open your command prompt and type in 'Node server.js' to start the node server. Once the server is started, you can access the node api with the url:

_http://localhost:8080/api/search/[word]/[2_digit_language_code]_

The UI is in the folder called UI, and can be opened with webstorm. Then right-click on 'index.html' to run the application. 

The api will return a JSON response like this: 

![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab8/screenshots/2017-10-18_22h46_57.png)

This response is built by first querying the google knowledge base API for keywords that match the search term, then the results are translated into the selected language and a list containing the original search terms and the translated terms is returned in the same json object. 

A couple of more examples of the api request from postman:

![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab8/screenshots/2017-10-18_22h47_37.png)
![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab8/screenshots/2017-10-18_22h50_23.png)

The UI is build using angular, and just provides a way for the user to type in a search term and pick a language, the UI will automatically start making requests to the node api as soon as the user stops typing.
![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab8/screenshots/2017-10-18_22h50_34.png)
![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab8/screenshots/2017-10-18_22h50_47.png)
![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab8/screenshots/2017-10-18_22h50_48.png)
![](https://github.com/DavidSaiyan/cs5551_DavidSaiyan_LabAssignments/blob/master/Lab8/screenshots/2017-10-18_22h51_04.png)
This code runs on Angular front-end with a Java Springboot backend.

In order to set up the Angular app, download the angular code in the release. Then run "npm install" to download the node packages required. Go into "\src\app\common\constants.ts" and change "BASE_API_URL" to the URL of your server. By default, Java Springboot will be on "http://localhost:8080/api". Save this file.

In order to set up our Java Spring backend, ensure that MySQL is installed and create a new schema where you want to view the data created. Download our Java Spring application and open it as a project in Spring Tools Suite. Set up the run configurations and the environment variables to point the project to start up from the Demo Application file, and input your database location, schema name, username, and password. Run "DemoApplication.java" to start the server.

Go back to the folder containing the Angular project and type "ng serve --open" into the CLI to start the application.
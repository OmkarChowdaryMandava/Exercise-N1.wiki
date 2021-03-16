Welcome to the Exercise-N1 wiki!

# [Heroku-Express](https://github.com/OmkarChowdaryMandava/Exercise-N1/blob/master/NodeJsMongoDB-main/1.png)
# [Database-Console](https://github.com/OmkarChowdaryMandava/Exercise-N1/blob/master/NodeJsMongoDB-main/2.png)
# 1. Heroku-Express
## Step 1: Create a project with express and nodejs
## Step 2: Install all the required dependencies using npm i express mongodb mongoose ejs
![](https://github.com/OmkarChowdaryMandava/Exercise-N1/blob/master/NodeJsMongoDB-main/3.png)

## Step 3: Create database for this app using mongodb atlas and also create collection and insert data into the collection and Retrieve data created from the database and it can be verified by using the localhost/db url.
## Step 4: Do "npm start". This will run the server locally.
![](https://github.com/OmkarChowdaryMandava/Exercise-N1/blob/master/NodeJsMongoDB-main/4.png)
![](https://github.com/OmkarChowdaryMandava/Exercise-N1/blob/master/NodeJsMongoDB-main/5.png)
![](https://github.com/OmkarChowdaryMandava/Exercise-N1/blob/master/NodeJsMongoDB-main/6.png)
## Step 5: Push your code to the github repository and make it public
## Step 6: Creating heroku app in the ide terminal with the following commands

### a) heroku login
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/5.png)

### b) heroku create (This will create the heroku app .)
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/5.png)
### c) git push heroku master (To deploy your app to Heroku, you typically use the git push command to push the code from your local repository’s master or main branch to your heroku remote.)
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%20(214).png)
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%20(215).png)
### d) heroku ps:scale web=1
## Step 3: Now you can view the "infinite-brook-61397" app running successfully using the URL link
[https://infinite-brook-61397.herokuapp.com/db](https://infinite-brook-61397.herokuapp.com/db)
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%20(216).png)
## Step 4: Screenshot of "infinite-brook-61397.herokuapp.com/" running successfully on heroku cloud running on free dynos and web npm start being the main page.
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%20(213).png)
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%20(222).png)

# 2.Database Console
## 1. Sign in to your mongoDb Atlas account using the url
[https://account.mongodb.com/account/login](https://account.mongodb.com/account/login)
## 2. Click on create a new cluster, then a new cluster would get created for the project
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/cluster1.png)
## 3. Below is the cluster created .Now click on Connect.
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%20(223).png)
## 4. After clicking on connect, the below window appears. Click on connect your application.
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%20(224).png)
## 5. Choose a connection method:
Select your driver and version and Add your connection string into your application code
Replace with the password for the Laxmanreddy123 user. Replace myFirstDatabase with the name of the database that connections will use by default. Ensure any option params are URL encoded. Then copy the URL string link and paste it in the MongoDB connection code snippet in the created app
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%20(225).png)
## 6. I am using Mongo compass here to connect to the cluster and create a database. You can do it in MongoDB Atlas as well.
Click on Create Database and give the Database name and the Collection name.
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%20(226).png)
## 7. Add data to the db by using insert document tab
https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%202021-03-15%20223254.png
![](https://github.com/manishkakarla/Exercise-N1/blob/master/screenshots/Screenshot%20(227).png)
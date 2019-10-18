#  Heroku Deployment QUIZ
### 
* What does The Heroku CLI require ? **Git**
* Which app on Heroku does prepare Heroku to receive your source code? **heroku create**
*  How do you ensure that at least one instance of the app is running ? **heroku ps:scale web=1**
* Which logging command can you view information about your running app? **heroku logs --tail**
* Why do we use a Procfile?  **to explicitly declare what command should be executed to start your app, a text file in the root directory of your application.**
* What does declare that this process type will be attached to the HTTP routing stack of Heroku, and receive web traffic when deployed? **web: node index.js declares a single process type, web, and the command needed to run it. **
* What is web dyno? **A dyno as a lightweight container that runs the command specified in the Procfile.**
How can you check how many dynos are running using the ps command ? **heroku ps**
* What are the contents of Heroku deployment ?
**1. Track your codebase in a Git repository**
**2. Add a Heroku Git remote**
**3. Add a Procfile**
**4. Listen on the correct port**
**5. Use a database or object storage instead of writing to your local filesystem**
**6. Complete language-specific setup**
**7. Deploy your app**
**8. Explore the Heroku platform**
* What is Heroku’s managed SQL database service? **Heroku Postgres**
* What are the contents of Heroku Postgres?
* **Provisioning Heroku Postgres**
* **Understanding Heroku Postgres plans**
* **Designating a primary database**
* **Sharing Heroku Postgres between applications**
* **Version support**
* **Legacy Infrastructure**
* **Performance analytics**
* **Local setup**
* **Using the CLI**
* **Heroku Postgres & SSL**
* **Connecting in Java**
* **Connecting in Ruby**
* **Connecting in JRuby**
* **Connecting in Python**
* **Connecting in Go**
* **Connecting in PHP**
* **Connecting in Node.js**
* **Connection permissions**
* **External connections (ingress)**
* **Migrating between plans**
* **Data Residency**
* **Removing the add-on**
* **Standard tools**
* **Support**
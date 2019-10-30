# Update/Delete Quiz
### 
* How does a client  send a request to a server ? **By using the HTTP protocol**
* Which element does define how the data will be sent? **The <form> element**
* What are the two most important attributes ? **action and method**
* Which attribute does define where the data gets sent? **action**
* Which attribute does define how data is sent? **method**
* What are the most common of method attributes ? **GET method and the POST method**
* Which method is used by the browser to ask the server to send back a given resource ? **The GET method**
* Which method does the browser use to talk to the server when asking for a response that takes into account the data provided in the body of the HTTP request? **POST method**
* Which attribute does let you specify the value of the Content-Type HTTP header included in the request generated when the form is submitted? **The enctype attribute**
* What does tell the server what kind of data is being sent? **Content-Type HTTP header**
* What are common types of attacks that can occur when you display data sent by a user back to the user or to another user?
**Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF)**
* What is the SQL injection? **It is a type of attack that tries to perform actions on a database used by the target web site.**
* Please explain 3 extra steps that you need to take, if you want to send files?
**1. Set the method attribute to POST because file content can't be put inside URL parameters.**
**2. Set the value of enctype to multipart/form-data because the data will be split into multiple parts, one for each file plus one for the text data included in the form body (if text is also entered into the form).**
**3. Include one or more File picker widgets to allow your users to select the file(s) that will be uploaded.**
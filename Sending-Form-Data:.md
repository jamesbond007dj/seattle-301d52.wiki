Sending Form Data:

A client (usually a Web browser) sends a request to a server (most of the time a web server like Apache, Nginx, IIS, Tomcat, etc.), using the HTTP protocol. The server answers the request using the same protocol.
The element defines how the data will be sent
The action attribute defines where the data gets sent
The method attribute defines how data is sent
The HTTP protocol provides several ways to perform a request; HTML form data can be transmitted via a number of different ones, the most common of which are the GET method and the POST method.
An HTTP request consists of two parts: a header that contains a set of global metadata about the browser's capabilities, and a body that can contain information necessary for the server to process the specific request
The GET method is the method used by the browser to ask the server to send back a given resource
The browser uses the POST method to talk to the server when asking for a response that takes into account the data provided in the body of the HTTP request
HTTP requests are never displayed to the user
If you need to send any sensitive piece of data, never use the GET method or you risk displaying it in the URL bar, which would be very insecure
If you need to send a large amount of data, the POST method is preferred because some browsers limit the sizes of URLs
Many servers limit the length of URLs they accept
Whichever HTTP method you use, the server receives a string that will be parsed in order to get the data as a list of key/value pairs
Because HTTP is a text protocol, there are special requirements for handling binary data
The enctype attribute lets you specify the value of the Content-Type HTTP header
HTML forms are by far the most common server attack vectors
Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF) are common types of attacks that can occur when you display data sent by a user back to the user or to another user
XSS lets attackers inject client-side script into Web pages viewed by other users
CSRF attackers try to escalate privileges to those of a higher-privileged user (such as a site administrator) to perform an action they shouldn't be able to do (for example, sending data to an untrusted user)
XSS attacks exploit the trust a user has for a web site, while CSRF attacks exploit the trust a web site has for its users
SQL injection is a type of attack that tries to perform actions on a database used by the target web site
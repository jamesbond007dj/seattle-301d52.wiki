# ETJ QUIZ
### 
* What are EJS Partials ? **head.ejs, header.ejs, and footer.ejs**
* What is The syntax to use an EJS partial ?  **<% include FILENAME %>**
* What do you use To loop over your data? **.forEach**
* What do EJS Locals and EJS Express Layouts provide? **These provide the ability to define different layouts like a sidebar layout and a full width layout and then call those on the fly.** 
* What do we use To echo a single variable? 

# ETJ CODE REVIEW
## SERVER.JS
### 
// load the things we need

var express = require('express');

var app = express();



// set the view engine to ejs

app.set('view engine', 'ejs');



// use res.render to load up an ejs view file



// index page 

app.get('/', function(req, res) {

	res.render('pages/index');

});



// about page 

app.get('/about', function(req, res) {

	res.render('pages/about');

});



app.listen(8080);

console.log('8080 is the magic port');

<!DOCTYPE html>

<html lang="en">

<head>

	<% include ../partials/head %>

</head>

<body class="container">



	<header>

		<% include ../partials/header %>

	</header>


## INDEX.EJS
### 


<!DOCTYPE html>

<html lang="en">

<head>

	<% include ../partials/head %>

</head>

<body class="container">



	<header>

		<% include ../partials/header %>

	</header>



	<main>

		<div class="jumbotron">

			<h1>This is great</h1>

			<p>Welcome to templating using EJS</p>

		</div>

	</main>



	<footer>

		<% include ../partials/footer %>

	</footer>

	

</body>

</html>

## ABOUT.EJS

<!DOCTYPE html>

<html lang="en">

<head>

	<% include ../partials/head %>

</head>

<body class="container">



	<header>

		<% include ../partials/header %>

	</header>



	<main>

		<div class="row">

			<div class="col-sm-8">

			

				<div class="jumbotron">

					<h1>This is great</h1>

					<p>Welcome to templating using EJS</p>

				</div>

				

			</div>

			<div class="col-sm-4">

				

				<div class="well">

					<h3>Look I'm A Sidebar!</h3>

				</div>



			</div>

		</div>

	</main>



	<footer>

		<% include ../partials/footer %>

	</footer>

	

</body>

</html>

## HEAD.EJS


<meta charset="UTF-8">

<title>Super Awesome</title>



<!-- CSS -->

<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">

<style>

	body 	{ padding-top:50px; }

</style>

## HEADER.EJS

<nav class="navbar navbar-default" role="navigation">

	<div class="container-fluid">



		<div class="navbar-header">

			<a class="navbar-brand" href="#">Brand</a>

		</div>



		<ul class="nav navbar-nav">

			<li><a href="/">Home</a></li>

			<li><a href="/about">About</a></li>

		</ul>

	  

	</div>

</nav>

## FOOTER.EJS

<p class="text-center text-muted">&copy; Copyright 2014 The Awesome People</p>

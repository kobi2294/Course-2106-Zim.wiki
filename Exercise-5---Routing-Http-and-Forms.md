# Exercise 5 Routing, Http and Forms
## Goals
In the exercise we are going to practice our skills in various angular modules
* Practice in app navigation with the `Router`
* Practice working with restful services using `Http`
* Practice working with user input using the `Forms` module

## Overview
We will create a movie browser that allows to watch a list of movies and add a new one. We will work with a json server that will serve restful API.

* On the screen we should see a navigation bar allowing us to enter 2 pages:
    * Movies list page
    * Add Movie page
* The movies list page fetches all the movies from the server and displays them as a card list
* The add movie page presents a form with 3 fields that allows the user to enter movie details: Name, Description and Poster url
    * All fields are required, as soon as the entire form is valid, a save button becomes enabled
    * When clicked, the save button saves the current info as a new movie

## Step 1 - Define routing
* Create an angular application using the angular cli
* Open VsCode on the new project
* Run `ng serve` and browse to `localhost:4200` to see the default page
* Delete all the html from `app.component.html` and replace it with a "Hello World" message, save, go back to the browser and see that the page is displayed.
* Add the components for the 2 pages - leave them empty
* Add the router module to app module, and define the routes

## Step 2 - Data Service
* Create a service that exposes all the API commands required for this application: GetAllMovies and SaveMovie
* The service should use base url that is stored in the environment object
* Return promises from all the api methods

## Step 3 - The Movies list page
* Create promise of 'Movie[]' in the typescript file
* On init, load the movies from the service
* In the html present the list of movies, make sure to display the poster nicely

## Step 4 - The Add Movie page
* Create the `FormGroup` and `FormControl` objects in the typescript
* Add required validation to all form controls
* Add CSS To present validation error as red border around the missing field
* Make the save button disabled when the form is invalid
* Implement the save method

Good Luck 💯 
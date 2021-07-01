## Day 06 - Http and Routing
### Projects
|     |     |
| --- | --- |
| [common servers](https://github.com/kobi2294/Course-2106-Zim/tree/main/Day%2006/common-servers) | Http Json Server project and data files |
| [fun-with-http](https://github.com/kobi2294/Course-2106-Zim/tree/main/Day%2006/fun-with-http) | Introduction to Http Client |
| [fun-with-routing](https://github.com/kobi2294/Course-2106-Zim/tree/main/Day%2006/fun-with-routing) | Introduction to in app routing |
| [ex5-solution](https://github.com/kobi2294/Course-2106-Zim/tree/main/Day%2006/ex5-solution) | Solution to exercise 5 |
| [jokes-app](https://github.com/kobi2294/Course-2106-Zim/tree/main/Day%2006/jokes-app) | Advanced Routing features |

### Introduction to HTTP, REST and JSON-SERVER
* We understood the nature of http connectionless protocol
* We learned about the conventions called RESTful service
* We saw how to create a quick mock restful api using `json-server`

### Introduction to Http in Angular
* We used `HttpClientModule` to provide our services with the `HttpClient` service
* We used the `HttpClient` Service to create web requests to an online api called [TV Maze](https://www.tvmaze.com/api)
* We saw that the `HttpClient` methods all return Observables
* We saw that it is preferable to use the `toPromise` operator, to convert the observable to promise.
* We understood that toPromise is about to be depricated and replaced with: 
    - firstValueFrom
    - lastValueFrom
* We saw how to use sites like [QuickType](https://app.quicktype.io/) and [JsonToTs](http://json2ts.com/) to automatically generate model for json data

### Introduction to routing
* How to use the router by importing the router module
* How to configure the router using `RouterModule.forRoot`
* We created a navigation bar using the `RouterLink` directive instead of `href`
* We saw how to mark the current page in the nav bar by using the `RouterLinkActive` directive and some CSS
* We saw how to divide our app into modules, specifically how to create a routing module to encapsulate navigation logic

### Advanced routing
* We saw how to pass parameters to a routed component
* We saw how to use RxJS to create a component that responds to parameters change
* We saw how to create a guard that communicates with the authentication service to prevent entering a page without login in first
* We saw how to make the guard and authentication service, play together to allow redirecting to the desired page after login
* We saw how to use `redirectTo` rules and `pathMatch: 'full'` to automatically redirect the root landing page to one of the specific pages



# Authentication & Authorization with Go, Gin, & JWT

Recently I attempted refactor a simple software system using [Go](https://go.dev/) and [Gin](https://gin-gonic.com/docs/) to include [JWT](https://jwt.io/) Authorization and Authentication. 

I built a simple Action Required (AR) service to learn Go and Gin and decided to expand my horizons by adding a JWT Authentication and Authorization layer to it. 

Although I found a number of blogs with good examples, I noticed that I was having a hard time to understand, implement, and debug their JWT software samples. I realized that I did not have a context to integrate the concepts I was using and decided to get it. A missing element in all of them was a good design description prior to the software examples. 

I wrote this repository to help me learn JWT Authorization and Authentication and to share what I learned.

This tutorial unfolds in two parts:
* `The AR Software System` - The Client, HTTP Server, HTTP Request/Response Handling logic, and the Database. We will be able to Create, Read entities, Update, and Delete AR entities. None of these operations will be constrained by Authentication or Authorization.
* `The Secured AR Software System` - We will enforce Authentication via email and password, to enable an actor to gain access to the AR service; and a JWT token, granted at authentication time, to allow an authenticated actor to CRUD their own AR entities. 
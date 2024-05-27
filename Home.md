# Authentication & Authorization with Go, Gin, & JWT

Recently I attempted refactor a simple software system using [Go](https://go.dev/) and [Gin](https://gin-gonic.com/docs/) to include [JWT](https://jwt.io/) Authorization and Authentication. 

I built a simple `Action Required (AR) service `to learn `Go` and `Gin` and decided to expand my horizons by adding a `JWT Authentication and Authorization` layer to it. 

While collaborating Intel with Intel collaborators in the early 1990s, I noticed them referring the things we agreed to do as `action required items`, instead of the all too common `to do list`. I asked them about it and learned that that their boss, Andy Groove, taught them that naming each of these agreements as an action required items, `AR`, helped them energize these lists by prioritizing, adding momentum, and acting on the agreements, instead of focusing on the `to do list`. Intrigued, I read Andy Groove's High Output Management and never looked back! 

Although I found a number of blogs with good examples, I noticed that I was having a hard time to understand, implement, and debug their `JWT` software samples. I realized that I did not have a context to integrate the concepts I was using and decided to get it. A missing element in all of them was a good design description prior to the software examples. 

I wrote this repository to help me learn JWT Authorization and Authentication and to share what I learned.

This tutorial unfolds in two parts:
* `The AR Software System` - The Client, HTTP Server, HTTP Request/Response Handling logic, and the Database. We will be able to Create, Read entities, Update, and Delete AR entities. None of these operations will be constrained by Authentication or Authorization.
* `The Secured AR Software System` - We will enforce Authentication via email and password, to enable an actor to gain access to the AR service; and a JWT token, granted at authentication time, to allow an authenticated actor to CRUD their own AR entities. 
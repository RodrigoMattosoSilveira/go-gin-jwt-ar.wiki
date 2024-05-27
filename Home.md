# Authentication & Authorization with Go, Gin, & JWT

I've been learning [Go](https://go.dev/) and love it. Recently, I wrote a simple `Action Required (AR) service `to learn how to integrate `Go` and [Gin](https://gin-gonic.com/docs/).

My next step was to refactor my simple `Action Required (AR) service ` include [JWT](https://jwt.io/) Authorization and Authentication.

I found a number of blogs with good examples about how to integrate `JWT` to a `Go/Gin` HTTP Server. Unfortunately, I had a hard time understanding the `JWT` elements of these blogs. I realized I required a better theoretical understanding on how integrate `JWT`.  

This tutorial unfolds in two parts:
* `The AR Software System` - The Client, HTTP Server, HTTP Request/Response Handling logic, and the Database. We will be able to Create, Read entities, Update, and Delete AR entities. None of these operations will be constrained by Authentication or Authorization.
* `The Secured AR Software System` - We will enforce Authentication via email and password, to enable an actor to gain access to the AR service; and a JWT token, granted at authentication time, to allow an authenticated actor to CRUD their own AR entities. 

### PS 
While collaborating Intel with Intel collaborators in the early 1990s, I noticed them referring the things we agreed to do as `action required items`, instead of the all too common `to do list`. I asked them about it and learned that that their boss, Andy Groove, taught them that naming each of these agreements as an action required items, `AR`, helped them energize these lists by prioritizing, adding momentum, and acting on the agreements, instead of focusing on the `to do list`. Intrigued, I read Andy Groove's High Output Management and never looked back! 
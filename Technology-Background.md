I'll assume that you are familiar with  `Go`, `Gin`, `SQLite`,  `HTTP web frameworks`. In case you need a refresher, please visit the [Go Tutorials](https://go.dev/doc/tutorial/), the [Accessing a relational database](https://go.dev/doc/tutorial/database-access) and [Developing a RESTful API with Go and Gin](https://go.dev/doc/tutorial/web-service-gin) in particular.

[Go](https://go.dev/) is a C-like software programming language developed at Google in 2007, to build fast and reliables products and services at massive scale. 

[Gin](https://gin-gonic.com/docs/) is a HTTP web framework written in `Go` (Golang); it features a Martini-like API, but with performance up to 40 times faster than Martini. 

A [JSON Web Token (JWT)](https://jwt.io/) is a signed (optionally encrypted) token (basically a string) with embedded information called `claims` and is defined in [RFC 7519](https://tools.ietf.org/html/rfc7519). It provides a secure mechanism to propagate information such as user identity and access rights in the form of a JSON document. 

[SQLite](https://www.google.com/search?q=sqlite3&ie=UTF-8&oe=UTF-8&hl=en-us&client=safari) is a C-language library that implements a small, fast, self-contained, high-reliability, full-featured, SQL database engine. SQLite is the most used database engine in the world.

[ComplileDaemon](https://pkg.go.dev/github.com/githubnemo/compiledaemon#section-readme) is a software development tool that watches .go files in a directory, or a directory tree, and invokes go build if a file changed. Nothing more.

 I'll use [cURL](https://curl.se/docs/manpage.html) to submit and examine HTTP Requests and examine HTTP Responses, leaving a nice Web UI for a later time.
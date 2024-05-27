# Technology Background

Following is a brief introduction of the main technologies used in this software system.

[Go](https://go.dev/) is a C-like software programming language developed at Google in 2007, to build fast and reliable products and services at massive scale.
 
A JSON Web Token (JWT) is a signed(optionally encrypted) token(basically a string) with embedded information called claims and is defined in [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519). It provides a secure mechanism to propagate information such as user identity and access rights in the form of a JSON document. 

JSON Web Token (JWT) s an Internet standard for creating data with optional signature and/or optional encryption whose payload holds JSON that asserts some number of claims. The tokens are signed either using a private secret or a public/private key.

[Gin](https://gin-gonic.com/docs/) is a [HTTP web framework](https://en.wikipedia.org/wiki/Web_framework)written in Go (Golang); it features a [Martini-like API](https://github.com/go-martini/martini), but with performance up to 40 times faster than Martini. 

[SQLite](https://www.sqlite.org/index.html) is a C-language library that implements a small, fast, self-contained, high-reliability, full-featured, SQL database engine. SQLite is the most used database engine in the world.

[ComplileDaemon](https://pkg.go.dev/github.com/githubnemo/compiledaemon#section-readme) is a software development tool that watches .go files in a directory, or a directory tree, and invokes go build if a file changed. Nothing more.

I'll use [cURL](https://curl.se/docs/manpage.html) to submit and examine HTTP Requests and examine HTTP Responses, leaving a nice Web UI for a later time.

I'll assume that you are familiar with Go, MySQL, HTTP web frameworks, and how to use [SQLite](https://www.google.com/search?q=sqlite3&ie=UTF-8&oe=UTF-8&hl=en-us&client=safari) and Gin with Go. In case you need a refresher, please visit the [Go Tutorials] (https://go.dev/doc/tutorial/), the [Accessing a relational database](https://go.dev/doc/tutorial/database-access) and [Developing a RESTful API with Go and Gin](https://go.dev/doc/tutorial/web-service-gin) in particular.
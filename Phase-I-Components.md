![Phase I Components](https://github.com/RodrigoMattosoSilveira/go-gin-jwt-ar/blob/main/out/src/uml/phase1-components/phase1-components.png)

We have 3 nodes, each with their own packages and components:
- `Client` - I'll use [cURL](https://curl.se/docs/manpage.html) to request HTTP server services and receive HTTP server responses; I'll integrate a nicer user experience later;
- `Action Required` - This is where the software system core logic resides, split into a couple of packages:
	- **HTTP Server** - I'll configure the Gin routers required to support the  HTTP server requests and responses; the Gin logic is completely under the hood, making it a very simple tool to integrate;
	- **Application Logic** - This is where the software system core logic resides, split into a few components:
		- _**Controller**_ - It exposes the routing required to handle the HTTP Requests and return the HTTP Responses; it also uses the CRUD interface (same as CRUD1) to interact any Service component that implements it; it includes logic to validate the requests; it uses the Service Interface to call application services. I'll integrated Gin Middleware components later;
		- _**Service**_ -  Logic that exposes the CRUD interface (same as CRUD1) to easily integrate to ANY Controller; it also uses the CRUD interface to interact with the repositories that implement it. For now, pass thru logic, that uses the Repository Interface to call the Repository logic;
		- _**Repository**_ - Logic that exposes the CRUD interface (same as CRUD1) to easily integrate to ANY Service; it also uses the SQL interface to interact with the database;
- `Database` - I'll use [SQLite](https://www.google.com/search?q=sqlite3&ie=UTF-8&oe=UTF-8&hl=en-us&client=safari), a fully SQL compatible, very effective and simple to use RBMS database.
## How to add a route in the router ? 

### Foreword

Router: means to dispatch web/api request to appropriate handling function ;)

Router is located in web/router.go

Router defines all paths accessible from the web, by path is meant the later part of the url, for example: 

http://127.0.0.1/map/0

**http://127.0.0.1** : Well that's your server designation (schema+host etc ;) )

**/map/0** : that's the path;)

More info there: https://github.com/gorilla/mux
 
### Lexicon

* Router: the thingy that stores relation from route to handling functions. 
* Controller: That's a "package" with one/multiple handling functions. Usually they're context related. 
* Handling function: function that handle a request, and has to provide a reply, in the appropriate format. 
* Path: that's the url's path 
* Variable: Path may contain variable, as for example /map/2 < 2 is a variable of the path. It's noted /map/{<variable name>} => /map/{map_id} and is accessible later on. 
* SubRouter: Subset of a router, matching a subset of a route; for example /map/2/city/55 may have a subrouter /map/{map_id} and have a handling function attached to /city/{city_id} 

### Layout

Router is created and filled in RouterSetup() function

All *Mw() functions are **middleware** and are used to perform functions on each incoming requests. 

RouterSetup() is where we will do most work here ;)

RouterSetup is itself splitted in multiple sections:

1. Web router section
  It's expected of this section to contains all web requests. 
  Please, don't variable directly to root (/{whatever}) 
2. API section
  Just below jsonAPI subrouter definition. It store links to all api related function. 
  As such, they'll begin with /api path 
3. Static section
  All files present in web/static folder will be served as is. 
4. Middleware hooks
  All middleware are added in order they're needed. We could attach middleware to subrouters as well.

### HowTo

Well that's quite simple: decide of a path you want to use ( for example /map/{map_id} )

Find appropriate sub/router: here base router is enough as it's a web route. 

Find or create appropriate controller, here grid_controller; 
and add to it the handle function. here `func Show(w http.ResponseWriter, req *http.Request)` 

call to `r.HandleFunc("/map/{map_id}", grid_controller.Show).Methods("GET")`, as we want to reply only to "GET" methods ... 

And now it's done. 

### Access to variable

web/tools/tools.go provide tools to acces variable passed in path: 

call on to `tools.HasValue(req, "map_id")` to know whether the variable has been set.
call to `tools.GetInt(req, "map_id")` to get it. 

String variable are possible, but at the moment tools doesn't have accessor for it ;) 

Don't try to get other kind of variable as int and string, it could get dangerous. 

### Middleware

They're just like other handling functions, almost ;) 

As a matter of fact they're actually function generator (means they get evaluated at EACH request ... loads of potential fun here ;p ) 

Basic definition and implementation of a middleware looks like this:

`func nothingMw(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, req *http.Request) {
		next.ServeHTTP(w, req)
        }
}`

**BUT** contrary to our usual request handler function, they **must** call on to `next.ServeHTTP(w, req)`

Note: you may call next.ServerHTTP whenever you wish within the function. This will call next middleware up to the actuall handling function. Thus all code after this call will be activated after request execution. 



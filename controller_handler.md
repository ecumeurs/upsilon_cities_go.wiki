## Controller: How to create request handling function

### Function definiton

Example: 

		// Show GET: /map/:id
		func Show(w http.ResponseWriter, req *http.Request) {
			// gard := context.Get(req, "map").(*grid.Grid)
			handler := db.New()
			defer handler.Close()

			grd := grid.New(handler)
			data := prepareGrid(grd)
			if tools.IsAPI(req) {
				tools.GenerateAPIOk(w)
				json.NewEncoder(w).Encode(data)
			} else {
				templates.RenderTemplate(w, "map\\show", data)
			}
		}

Be nice and comment the function as such: 

`//<FunctionName> <Method>: <FullPath>`

Function parameters are bound to be these as well ;)

### Expectations 

Each Handling function MUST end with 

			if tools.IsAPI(req) {
				tools.GenerateAPIOk(w)
				json.NewEncoder(w).Encode(data)
			} else {
				templates.RenderTemplate(w, "map\\show", data)
			}

First part will handle API reply ( serializing to json provided data ) 
Second part will render HTML with appropriate data. 

If you expect to perform DB request, you should invoke a new handler, and NEVER forget to Close it: thus

			handler := db.New()
			defer handler.Close()

### Templating

Templating will require a **data**-base to be provided, it will be explored within the template. It can be any struct or data type ( a string for example ) 
But the template will also require a template name to be provided. In this example the template name is "map\\show" 

### API

web/tools/tools.go provide several functions related to API stuff

*  `tools.IsAPI(req)` : will tell if current request is API related or not 
*  `tools.GenerateAPIOk(w)` will prepare json reply to tell that everything went well
  * among other, it will mark this request reply as a 200 ;) 
* `tools.GenerateAPIError(w, string)` will reply with error (500) and provide an error message to the caller. Please be as explicit as can be. Note as well, error message should be as actionable as possible ! 
Of course some error can't be acted upon ... but still ;)

### Alternate ends 

A Web request may end up with a redirection ( for example validating a creation will usually redirect user to the display of its creation: POST /map => GET /map/{id}  )

For this use: `tools.Redirect(w, req,"/map")` in place of template rendering ! Dont forget to return  ;) any other write = death to you and your familly.

When request should fail for any reason use: `tools.Fail(w,req,"reason", "redirect route")`


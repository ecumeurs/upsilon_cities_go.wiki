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
Second part will render HTML with appropriate data. See templating for more information.

If you expect to perform DB request, you should invoke a new handler, and NEVER forget to Close it: thus

			handler := db.New()
			defer handler.Close()

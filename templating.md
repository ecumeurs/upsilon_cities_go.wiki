### Where's What

Official doc: https://golang.org/pkg/html/template/

Note: it's based also on this: https://golang.org/pkg/text/template/

Check: https://curtisvermeeren.github.io/2017/09/14/Golang-Templates-Cheatsheet

Means we can call on struct functions, and range over maps as well !!!

Used doc for templating system here: https://hackernoon.com/golang-template-2-template-composition-and-how-to-organize-template-files-4cb40bcdf8f6

Other doc: https://astaxie.gitbooks.io/build-web-application-with-golang/en/07.4.html

Most of the files we will use will be stored in **web** folder

* controllers: Well that's where you'll gather data and select which template to display
* templates: That's where you will have all your template ( html renderers ) 
  * all templates must follow a simple <context>/<name> layout
  For example: the template to display a map (for example in return to /map/{map_id} => Show ) would be stored in folder map in file show.html.tmpl
  * all templates file must have extension .html.tmpl
* shared: these template files are added to all template. They're tools and meant to be used with {{template "name" .}}; if the template should only be used for example to display maps, use layouts/map instead.
* layout: layouts are base layout files ( contains <html> <head> <body > ... ) its if you want to really tweak general appearance. create a folder using same rules as templates and add your layout(s) in there, they 'll be added to the stack when computing the template. 
* static: Contains static files served by the webserver, like javascripts, css, images, etc ...
  * css
  * js

And that's it !

### Reloading required ?

When altering **templates** or **shared** or **layout** no reloading should be required. 

### Basic template layout

When you create a new template, at least use this as base:

        {{define "title"}} Some title {{end}}
        {{define "content"}}

        {{end}}

It's in fact two templates ;)

First one is **title** and will be used to generate web page title.

Second one is **content** and will be copy/pasted to <body> of the layout. 

### How does it work

Within the template definition, everything you write will be copy pasted as is to the final html page. thus


        {{define "content"}}
        <h1> Hello World </h1> 
        {{end}}

will simply display a Hello world ;)

But you've probably given the template some data in the controller: 

		templates.RenderTemplate(w, "map\\show", data)

This data will be accessible using a nice command in the template. Lets have data set to a struct { Name="Bob" }


        {{define "content"}}
        <h1> Hello {{.Name}} </h1> 
        {{end}}

Will display: Hello Bob

This also work with struct nesting: struct { City: { Name= "Bobville" } }


        {{define "content"}}
        <h1> Welcome to {{.City.Name}} </h1> 
        {{end}}

Will display: Welcome to Bobville

If data contains an array [1,2,3], it can be accessed thus: 


        {{define "content"}}
        <h1> {{ range . }} {{.}}, {{end}} ! </h1> 
        {{end}}

Will sadly display 1,2,3, !

You can combine both struct and arrays as you wish, so long {{ range .Whatever }} point to an array and is closed by {{ end }}

Within this block {{ . }} will refere to current item in Array. 

Within this block {{ $. }} will refere to ancestor 

Its also possible to have some conditional using {{ if eq .ID 1 }} (bash style :p ) {{end}}{{- else}} whatever  {{ end }}
where equality is eq ; not equal is ne ; and I would guess lt/le gt/ge  should exist as well ;) 

And to finish the most important: 

{{ define "name" }} template content ... {{ end }}

Can be invoked in the template using:  {{ template "name" . }} 


### Function

It seem we can add function, but I haven't experimented with that yet, nor I have added it to the API ;)
Based on https://astaxie.gitbooks.io/build-web-application-with-golang/en/07.4.html

https://curtisvermeeren.github.io/2017/09/14/Golang-Templates-Cheatsheet#functionCalls


Globally: one can call struct functions directly ( for example `func (u User) Jump() string` can be called using 
`{{.User.Jump}}` provided User is present in current context ;) 

If you want to access data from outside current controller scope, you need to feed the template with the data in another fashion: by adding functions. 

To add function go to `web/templates/functions.go` 
There you can register functions that will be callable in any templates. Note: you MUST forward declare every functions in 
`PreLoadFunctions()` otherwise template parsing will crash. 

You may provide a full implementation whenever you'll require the data ... Of course LoadFunctions will do the trick if necessary, but controller can provide them himself. 

Hopefully we'll get a link to this through middleware as well someday ;) 

Once the function is registered simply call on it  (for example function IsLogged() bool) => `{{ if IsLogged }} Logged {{ else }} Not logged {{end }}`

### Existing functions

You may find implementation here: web/templates/functions.go
Note: most of these functions are also available through web/tools/tools.go and are available to Controllers. 

* `IsLogged() bool` tell whether user is logged or not (ahah)
* `IsAdmin() bool` tell whether user is admin or not
* `CurrentUser() *User`, error provide access to current user. Expected is user is logged. otherwise it's gonna be though. 
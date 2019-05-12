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



        package main

        import (
            "fmt"
            "html/template"
            "os"
            "strings"
        )

        type Friend struct {
            Fname string
        }

        type Person struct {
            UserName string
            Emails   []string
            Friends  []*Friend
        }

        func EmailDealWith(args ...interface{}) string {
            ok := false
            var s string
            if len(args) == 1 {
                s, ok = args[0].(string)
            }
            if !ok {
                s = fmt.Sprint(args...)
            }
            // find the @ symbol
            substrs := strings.Split(s, "@")
            if len(substrs) != 2 {
                return s
            }
            // replace the @ by " at "
            return (substrs[0] + " at " + substrs[1])
        }

        func main() {
            f1 := Friend{Fname: "minux.ma"}
            f2 := Friend{Fname: "xushiwei"}
            t := template.New("fieldname example")
            t = t.Funcs(template.FuncMap{"emailDeal": EmailDealWith})
            t, _ = t.Parse(`hello {{.UserName}}!
                        {{range .Emails}}
                            an emails {{.|emailDeal}}
                        {{end}}
                        {{with .Friends}}
                        {{range .}}
                            my friend name is {{.Fname}}
                        {{end}}
                        {{end}}
                        `)
            p := Person{UserName: "Astaxie",
                Emails:  []string{"astaxie@beego.me", "astaxie@gmail.com"},
                Friends: []*Friend{&f1, &f2}}
            t.Execute(os.Stdout, p)
        }


## Session 

Based on : https://www.gorillatoolkit.org/pkg/sessions#overview
Using: https://github.com/antonlindstrom/pgstore

### Tools added

in web/tools package: 
`func GetSession(w http.ResponseWriter, r *http.Request) *sessions.Session` will grant you access to a Session. 

`func CloseSession(session *sessions.Session, w http.ResponseWriter, r *http.Request)` will nicely Close session. Means it will be dumped.

### Usage 

When you need access to session call on tools.GetSession() do your things and when finished with it ... well that's all ;)

If you want explicitely to Close a session call tools.CloseSession() => it will ensure all related data are destroyed. 

To set some data : 

`session.Values["foo"] = "bar"`

To get some data: 

`session.Values["foo"].(string)` // need to be casted. 

you can test casting: 

    if person, ok := val.(*Person); !ok {
        // Handle the case that it's not an expected type
    }

### Flash Value 

Flash are valid only up until next read; they're nice to provide message like "Successfully created region" or things like that that have a really small life time but that need to survive a 302 redirect. 

    // Get the previous flashes, if any.
    if flashes := session.Flashes(); len(flashes) > 0 {
        // Use the flash values.
    } else {
        // Set a new flash.
        session.AddFlash("Hello, flash messages world!")
    }

### Storing non standard types

If you want to keep structs in session you need to register it in `router.initConverters()` using this method: 

web/router.go: 


    import(
        "encoding/gob"
        "github.com/gorilla/sessions"
    )

    type Person struct {
        FirstName    string
        LastName     string
        Email        string
        Age            int
    }

    type M map[string]interface{}

    func initConverters() {

        gob.Register(&Person{})
        gob.Register(&M{})
    }


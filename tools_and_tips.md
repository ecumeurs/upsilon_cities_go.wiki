### Commits 

Don't forget (like me) to annotate your commits with reference to issues when possible ;)

To do so, simply write #<issue id> in the commit, along with your commit message

### Logs

Use go log ;) 

like  `log.Printf("Hello %s", "World")`
It also provide a killer log `log.Fatalf("Death or TchiTchi")` which will kill the app right after displaying the log. 

Try also to contextualize log by prepending the log with package name or something significant. ("City: Updated City %d ..."; "Grid: Created road ...") It helps when file name is unique acros the project ;) but don't count too much on it.

### Tests

Each packages in `lib` should have a `<package>_test.go` file associated

Tests within this file must: 

* Have a name: `Test<Something>(t *testing.T)` 
* Name must be quite specific and descriptive (may be a quite long name actually ;p)

OR in case of benchmark use: 

* Have a name: `Test<Something>(b *testing.B)` 

More infos: https://golang.org/pkg/testing/ 

Running test by calling : 

`go test path/to/package` 

More arguments here: https://golang.org/cmd/go/#hdr-Testing_flags

Tests can be grouped thus

`
func TestFoo(t *testing.T) {
    // <setup code>
    t.Run("A=1", func(t *testing.T) { ... })
    t.Run("A=2", func(t *testing.T) { ... })
    t.Run("B=1", func(t *testing.T) { ... })
    // <tear-down code>
}
`

This allow to have a single instance of setup / tear down of the environment. 


### API 

Read json from website ( web page send json data to server ) 



    func test(rw http.ResponseWriter, req *http.Request) {
        decoder := json.NewDecoder(req.Body)
        var t test_struct
        err := decoder.Decode(&t)
        if err != nil {
            panic(err)
        }
        log.Println(t.Test)
    }

### Debug

https://github.com/Microsoft/vscode-go/wiki/Debugging-Go-code-using-VS-Code

install delve: go get -u github.com/go-delve/delve/cmd/dlv

Ensure:  .vscode/launch.json 
Must looks like that :

    
        {
            "name": "Launch",
            "type": "go",
            "request": "launch",
            "mode": "auto",
            "program": "${workspaceFolder}",
            "env": {},
            "args": []
        },
        {
            "name": "Remote",
            "type": "go",
            "request": "launch",
            "remotePath": "${workspaceFolder}",
            "mode": "remote",
            "port": 2345,
            "host": "127.0.0.1",
            "program": "${workspaceFolder}",
            "env": {},
            "args": []
        }


execute this (instead of upsilon_cities_go) 

    dlv debug --headless --listen=:2345 --log --api-version=2

Start the app with nice debug ;) 

Should work fine enough.
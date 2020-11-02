Joining the project:
* [Install Go](https://golang.org/doc/install)
* [A short tutorial about programming in go](https://tour.golang.org/welcome/1)
* Download the project and move it to "/home/username/go/src" on Linux and "personal folder/go/src" on Windows
* Get in the project folder and download the dependancies:      
`go get github.com/gorilla/mux github.com/gorilla/context github.com/gorilla/Sessions github.com/lib/pq github.com/felixge/httpsnoop github.com/oxtoacart/bpool github.com/antonlindstrom/pgstore golang.org/x/crypto/bcrypt`   

* [Get PostgreSQL](https://www.postgresql.org/download/)
* Create your database with PostgreSQL
* Configure your project by creating a system.json & gameplay.json in the config folder. Copy the informations from config.go.sample and change the values to match the config you want (database name, system directory separator (linux:"/", windows:"\\")
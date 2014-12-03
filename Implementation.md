## Architecture

You can find a short description about the current architecture of the project bellow.

 - slave 
  - Receives url from master and loads url in a browser. 
  - Compatible with OS X and Linux operating systems with Google Chrome installed. 
 - master
  - Receives JSON from the user input.
  - Parses the input and passes JSON to proper slave. 
  - Compatible with OS X. 

## Tests

In order to run the tests, first install [Go](https://golang.org/)'s [testify](https://godoc.org/github.com/stretchr/testify) package with the command

    dashboard-controller$ go get github.com/stretchr/testify

There are two ways to run the unit tests. In case you wish to run only one test file, then navigate into the directory where the test file is located, and run the tests with 'go test'. For example, in the master directory that contains master.go and master_test.go, run

    dashboard-controller/src/master$ go test 
 
You can also run the tests from the root directory by specifying the package name after 'go test'. 

    dashboard-controller$ go test master
 
The -cover flag will output the test coverage %. 

    dashboard-controller/src/master$ go test -cover

For more testing options, please see the this [Go blog post](http://blog.golang.org/cover). 

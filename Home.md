# Annotations in go

## Why

Writing restful-services in golang is fairly cumbersome. Both with the standard http-library as with frameworks like gin-gonic you need to write quite some code to create a simple service. 
Since I do like Java's "jax-rs" approach (using annotations), I was wondering if we can use the same declarative approach in golang.
This blog describes the experiment. The end result can be found at https://github.com/MarcGrol/golangAnnotations.

## Prior work

The go language does not support annotations as a first-class citizen. However the makers of the language added just enough facilities to roll your own. Existing examples can be found here: 
 - https://blog.golang.org/generate
 - https://clipperhouse.com/gen/

In the second example the annotations are packed inside regular comments. Consequently, the AST-library (from the go standard library) is used to parse the go source-code (including its special comments). A code-generator is then triggered to create additional source-code. 
This generated code is just committed with the rest of your code. One advantage of this approach is that the generated-code is not some magical bytecode (like in Java) but easily readable and debuggable source-code. 

## Our approach to create "jax-rs"-like annotations

### Annotations
It all starts with adding annotations to our own go source-code.
I did not re-invent a new syntax for go-annotations. To make the annotations easily recognizable, the annotations are modelled like in Java. Annotations can be attached to structs, enums, functions, methods and interfaces.

Multiple annotations can be attached to a single construct.

Example:

    package tourdefrance
    
    // @RestService( path = "/api/tour" )
    type TourService struct{}
    
    type EtappeResult struct{ ... }
    
    // @RestOperation( method = "PUT", path = "/{year}/etappe/{etappeUid}" )
    func (ts *TourService) addEtappeResults(c context.Context, year int,
                                        etappeUid string, results EtappeResult) error {
        // ...
        return nil
    }


### Parsing

When we parse this code, the golang's ast-library spits out something like this:  [Example](https://github.com/MarcGrol/golangAnnotations/wiki/Example-of-ast-tree)

This hairy ast-tree is then transformed into a simplified intermediate representation. Coding this transformation was fairly tedious and is covered by solid unit tests.
Currently the following constructs are extracted from the ast:
 - structs with their fields and methods
 - enumerations with their literals
 - functions and methods with their input and output params
 - interfaces with operations, with their input- and output params

This is the resulting intermediate representation (simplified):

    {
        packageName: "tourdefrance",
        structs: [
            {
                docLines: ["// @RestService( path = \"/api/tour\" )"],
                name: "TourService",
                operations: [
                    {
                        docLines: ["// @RestOperation( method = \"PUT\", path = \"/{year}/etappe/{etappeUid}\""],
                        name: "addEtappeResults",
                        inputArgs: [
                            {name: "c", typeName: "context.Context"},
                            {name: "year", typeName: "int"},
                            {name: "etappeUid", typeName: "string"},
                            {name: "results", typeName: "EtappeResult"}
                        ],
                        outputArgs: [
                            {typeName: "error"},
                        ],
                    }
                ]
            }
        ]
    }


 
### Code-generation
Once we have a fully populated intermediate representation, we can feed it into a code-generator. This generator is based on go's "text/template"-library and from the templates the annotations are accessible.

Based on our rest-annotations the following predictable code is generated to handle all HTTP stuff.
[Example](https://github.com/MarcGrol/golangAnnotations/wiki/example-of-generated-code)
In addition to this, type-strong helper-code is generated to ease integration testing of your services over http.

### Triggering our tool to parse-generate

We use go's "go generate"-command to trigger our tool for each package in a project.
"go generate" looks for source code with a comment starting with "//go:generate" and executes the command that follows in the current directory. In our case this is our "golangAnnotations"-executable that parses and generates for the current directory.
When no annotations are found or recognized, nothing happens. Of course the "golangAnnotations" can also be called directly to trigger the process in a specific directory. 

# Conclusion

Go offers just enough facilities to create declarative annotations. 
I consider this experiment a success and will continue to evolve the project.
Besides rest-annotations, we have also added annotations to help doing event-sourcing, event-handling, datastore CRUD and documentation generation.
Now the hard work is done, new annotations and generators can relatively easily be added.
Does anybody have a suggestion where this approach might also shine?


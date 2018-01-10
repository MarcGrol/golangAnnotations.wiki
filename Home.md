# Annotations in go

## Why

Writing restfull-services in go is fairly cumbersome. Both with the standard http-library as with frameworks like gin-gonic you need to write quite some code to create a simple service. 
Since I do like Java's "jax-rs" approach (using annotations), I was wondering if we can use the same declarative approach in go.
This blog describes the experiment. The end result can be found at https://github.com/MarcGrol/golangAnnotations.

## Prior work

The go language does not support annotations as a first-class citizen. However the makers of the language added just enough facilities to roll your own. Existing examples can be found here: 
 - https://blog.golang.org/generate
 - https://clipperhouse.github.io/gen/

In the second example the annotations are packed inside regular comments. Consequently, the standard ast-library is used to parse the go source-code (including its special comments). A code-generator is then triggered to create additional source-code. 
This generated code is just committed with the rest of your code. One advantage of this approach is that the generated-code is not magical bytecode (like in Java) but easily readable and debuggable source-code. 

## Approach to create "jax-rs"-like annotations

### Annotations
It all starts with adding annotations to our own go source-code.
I did not re-invent a new syntax for go-annotations. To make the annotations easily recognizable, the annotations are modelled like in Java. Annotations can be attached to structs, enums, functions, methods and interfaces.

Multiple annotations can be attached to a single construct.

Example:

	package tourdefrance

	//go:generate golangAnnotations -input-dir .

	// @RestService( path = "/api/tour" )
	type TourService struct{}

	type EtappeResult struct{ ... }

	// @RestOperation( method = "PUT", path = "/{year}/etappe/{etappeUid}" )
	func (ts *TourService) addEtappeResults(c context.Context, year int, etappeUid string, results EtappeResult) error {
		return nil
	}


### Parsing

When we parse this code, the golang's ast-library spits out something like this:  https://github.com/MarcGrol/golangAnnotations/wiki/Example-of-ast-tree.

This hairy ast-tree is then transformed into a simplified intermediate representation. Coding this transformation was fairly tedious and is covered by solid unit tests.
Currently the following constructs are extracted from the ast:
 - structs with their fields
 - functions and methods with their input and output params
 - interfaces  with their input and output params

This is the resulting intermediate representation (simplified):

    parsedSources := ParsedSources{
        PackageName: "tourdefrance",
        Structs:     []model.Struct{
	        {
	      	     DocLines:   []string{"// @RestService( path = "/api/tour" )"},
	             Name:       "TourService",
	             Operations: []model.Operation{
	                {
	              	    DocLines:   []string{"// @RestOperation( method = "PUT", path = "/{year}/etappe/{etappeUid}"},
			            Name:       "addEtappeResults",
	              	    InputArgs:  []model.Field{
	              	        { Name: "c",         TypeName: "context.Context" },
                                { Name: "year",      TypeName: "int" },
	              	        { Name: "etappeUid", TypeName: "string" },
	              	        { Name: "results",   TypeName: "EtappeResult" },
	              	    },
	              	    OutputArgs: []model.Field{
	              	        { TypeName: "error" },
	              	    },
	                },
	            },
	        },
	    },
	}
 
### Code-generation
Once we have a fully populated intermediate representation, we can feed it into a code-generator. This generator is based on go's "text/template"-library and from the templates the annotations are accessible.

Based on our rest-annotations the following predictable code is generated to handle all HTTP stuff.
https://github.com/MarcGrol/golangAnnotations/wiki/example-of-generated-code
In addition to this, also typestrong helper-code is generated to ease integration testing of your services over http.

### Triggering our tool to parse-generate

We use go's "go generate"-command to trigger our tool for each package in a project.
"go generate" looks for source code with a comment starting with "//go:generate" and executes the command that follows in the current directory. In our case this is our "golangAnnotations"-executable that parses and generates for the current directory.
When no annotations are found or recognized, nothing happens. Of course the "golangAnnotations" can also be called directly to trigger the process in a specific directory. 

# Conclusion

Go offers just enough facilities to create declarative annotations. 
I consider this experiment a success and will continue to evolve the project.
Besides rest-annotations, I also added annotations to help doing event-sourcing.
Now the hard work is done, new annotations/generators can be easily added.
I challenge everybody to come up with other useful annotations. I will help implement them.






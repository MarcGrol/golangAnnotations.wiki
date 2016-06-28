# Annotations in go

## Why

Writing restfull-services in go is fairly cumbersome. Both with the standard http-library as with frameworks like gin-gonic you need quite some code to write a simple service. 
Since I do like Java's jax-rs approach (using annotations), I was wondering if we can use the same declarative approach in go.
This blog describes the experiment. The end result can be found at https://github.com/MarcGrol/golangAnnotations.

## Prior work

The go language does not support annotations as a first-class citizen. However the makers of the language added just enough facilities to roll your own. Existing examples can be found here: 
 - https://blog.golang.org/generate
 - https://clipperhouse.github.io/gen/

In both of these examples, the annotations are packed in regular comments. Consequently, the standard ast-library is used to parse the go source-code including its special comments. A code-generator is then triggered to create the missing boilerplate code. This generated code just becomes part of your application. One advantage of this approach is that the generated-code is not magical (like in Java) but easily readable and debuggable. 

## My experiment

### Annotations
It all starts with adding annotations your go source-code.
I did not re-invent a new syntax for go-annotations. To make them easily recognizable, I modelled them after Java annotations. Annotations can be attached to the following constructs:
 - structs and struct-fields
 - operations and methods
 - interfaces

Multiple annotations can be attached to a single construct.

Example:

	package tourdefrance

	//go:generate golangAnnotations -input-dir .

	// @RestService( path = "/api/tour" )
	type TourService struct{}

	type EtappeResult struct{ ... }

	// @RestOperation( method = "PUT", path = "/{year}/etappe/{etappeUid}" )
	func (ts *TourService) addEtappeResults(year int, etappeUid string, results EtappeResult) error {
		return nil
	}


### Parsing

When we parse this code, the golang's ast-library spits out something like this:  https://github.com/MarcGrol/golangAnnotations/wiki/Example-of-ast-tree.

This big ast-tree is then transformed into a simplified intermediate representation. Coding this transformation was fairly tedious and is covered by solid unit tests.
Currently the following constructs are recognized:
 - structs with their fields
 - operations and methods with their input and output params
 - interfaces  with their input and output params

This is the resulting intermediate representation (simplified):

    parsedSources := ParsedSources{
    	PackageName: "tourdefrance",
   		Structs: []model.Struct{
	        {
	      	     DocLines:   []string{"// @RestService( path = "/api/tour" )"},
	             Name:       "TourService",
	             Operations: []model.Operation{
	                {
	              	    DocLines:   []string{"// @RestOperation( method = "PUT", path = "/{year}/etappe/{etappeUid}"},
			            Name:       "addEtappeResults",
	              	    InputArgs:  []model.Field{
	              	        { Name: "year",      TypeName: "int" },
	              	        { Name: "etappeUid", TypeName: "string" },
	              	    },
	              	    OutputArgs: []model.Field{
	              	        { TypeName: "EtappeResult" },
	              	        { TypeName: "error" },
	              	    },
	                }
	            }
	        } 
	    } 
	}
 
### Code-generation
Once we have a fully populated intermediate representation, we can feed it into a code-generator. This generator is based on go's "text/template"-library and understands our annotations.

It generates the following predictable code to handle all HTTP stuff.
https://github.com/MarcGrol/golangAnnotations/wiki/Generated-code-to-handle-HTTP-request
In addition to this, it also creates helper-code to ease integration testing of your restfull-services.


### Triggering our tool to parse-generate

We use go's "go generate"-command to trigger our process for each package in a project.
"go generate" looks for source code with a comment starting with "//go:generate" and executes the command that follows. In our case "golangAnnotations -input-dir .". This executes our program in a specific directory.
When no annotations are found or recognized, nothing happens. Of course the "golangAnnotations" cab also be called directly to trigger the process in a specific directory. 

# Conclusion

Go offers just enough facilities to create declarative annotations. 
I consider this experiment a success and will continue to evolve the project.
Now the hard work is done, new annotations/generators can be easily added.
I challenge everybody to come up with other useful annotations. I will help implement the first few.






# Annotations in go

## Why

Writing restfull-services in go is fairly cumbersome. Both with the standard http-library as with frameworks like gin-gonic you need quite some code to write a simple service. 
Since I do like Java's jax-rs approach (using annotations), I was wondering if we can use the same declarative approach in go.
This blog describes the experiment. The end result can be found at https://github.com/MarcGrol/golangAnnotations.

## Prior work

The go language does not support annotations as a first-class citizen. However the makers of the language added just enough facilities to roll your own. Existing examples can be found here: 
 - https://blog.golang.org/generate
 - https://clipperhouse.github.io/gen/

In both of these examples, the annotations are packed in regular comments. Consequently, the standard ast-library (see https://golang.org/pkg/go/ast/) is used to parse the go source-code including its special comments. A code-generator is then triggered to create the missing boilerplate code. This generated code just becomes part of your application. One advantage of this approach is that the generated-code is not magical (like in Java) but easily readable and debuggable. 

## My experiment

I use this same approach. It all starts with parsing your go source-code.
Consider the following piece of code:

	package anotherRestExample

	// @RestService( path = "/api/tour" )
	type TourService struct{}

	type EtappeResult struct{}

	// @RestOperation( method = "PUT", path = "/{year}/etappe/{etappeUid}" )
	func (ts *TourService) addEtappeResults(year int, etappeUid string, results EtappeResult) error {
		return nil
	}


When we parse this code, the ast-library spits out something like this:  https://github.com/MarcGrol/golangAnnotations/wiki/Example-of-ast-tree.

This big and rough ast-tree is than converted into the following simplified intermediate representation:

    parsedSources := ParsedSources{
    	PackageName: "anotherRestExample",
   		Structs: []model.Struct{
	        {
	      	     DocLines:   []string{"// @RestService( path = "/api/tour" )"},
	             Name:       "TourService",
	             Operations: []model.Operation{
	                {
	              	    DocLines:   []string{"// @RestOperation( method = "PUT", path = "/{year}/etappe/{etappeUid}"},
					    Name:       "addEtappeResults",
	              	    InputArgs:  model.Field{
	              	        { Name: "year",      TypeName: "int" },
	              	        { Name: "etappeUid", TypeName: "string" },
	              	    },
	              	    OutputArgs: model.Field{
	              	        { TypeName: "EtappeResult" },
	              	        { TypeName: "error" },
	              	    },
	                }
	            }
	        } 
	    } 
	}
   
This intermediate representation is than feeded to a code generator to generate the following predictable code.


	func (ts *TourService) HttpHandler(parentRouter *mux.Router) http.Handler {
		subRouter := parentRouter.PathPrefix("/api/tour").Subrouter()

		subRouter.HandleFunc("/{year}/etappe/{etappeUid}", addEtappeResults(ts)).Methods("PUT")

		return parentRouter
	}

	func addEtappeResults(service *TourService) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			var err error

			// extract url-params
			pathParams := mux.Vars(r)
			yearString, exists := pathParams["year"]
			if !exists {
				handleError(myerrors.NewInvalidInputError(fmt.Errorf("Missing path param 'year'")), w)
				return
			}
			year, err := strconv.Atoi(yearString)
			if err != nil {
				handleError(myerrors.NewInvalidInputError(fmt.Errorf("Invalid path param 'year'")), w)
				return
			}
			etappeUid, exists := pathParams["etappeUid"]
			if !exists {
				handleError(myerrors.NewInvalidInputError(fmt.Errorf("Missing path param 'etappeUid'")), w)
				return
			}

			// read abd parse request body
			var results EtappeResult
			err = json.NewDecoder(r.Body).Decode(&results)
			if err != nil {
				handleError(myerrors.NewInvalidInputError(fmt.Errorf("Error decoding request payload:%s", err)), w)
				return
			}

			// call business logic
			err = service.addEtappeResults(year, etappeUid, results)
			if err != nil {
				handleError(err, w)
				return
			}

			// write response body
			w.WriteHeader(http.StatusNoContent)
		}
	}







	// Generated automatically by golangAnnotations: do not edit manually

	package myrest

	import (
		"context"
		"encoding/json"
		"net/http"

		"github.com/gorilla/mux"
	)

	// HTTPHandlerWithRouter registers endpoint in existing router
	func (ts *TourService) RegisterHTTPEndpoints(router *mux.Router) {
		subRouter := router.PathPrefix("/api/tour").Subrouter()

		subRouter.HandleFunc("/{year}", getTourOnUID(ts)).Methods("GET")
		subRouter.HandleFunc("/{year}/etappe", createEtappe(ts)).Methods("POST")
		subRouter.HandleFunc("/{year}/etappe/{etappeUID}", addEtappeResults(ts)).Methods("PUT")
		subRouter.HandleFunc("/{year}/cyclist", createCyclist(ts)).Methods("POST")
		subRouter.HandleFunc("/{year}/cyclist/{cyclistUID}", markCyclistAbondoned(ts)).Methods("DELETE")
	}

	// getTourOnUID does the http handling for business logic method service.getTourOnUID
	func getTourOnUID(service *TourService) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			var err error

			c := context.Background()

			// start parameter validation
			validationErrors := []errorh.FieldError{}

			year, fieldError := httpparser.ExtractNumber(r, "year", true)
			if fieldError != nil {
				validationErrors = append(validationErrors, *fieldError)
			}
			if len(validationErrors) > 0 {
				errorh.HandleHTTPError(c, errorh.NewInvalidInputErrorSpecific(0, validationErrors), w, r)
				return
			}
			// end of parameter validation

			// call business logic
			var result *Tour
			result, err = service.getTourOnUID(c, year)
			if err != nil {
				errorh.HandleHTTPError(c, err, w, r)
				return
			}

			// write OK response body
			w.Header().Set("Content-Type", "application/json")
			json.NewEncoder(w).Encode(result)
		}
	}

	// createEtappe does the http handling for business logic method service.createEtappe
	func createEtappe(service *TourService) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			var err error

			c := context.Background()

			// read and parse request body
			var etappe Etappe
			err = json.NewDecoder(r.Body).Decode(&etappe)
			if err != nil {
				errorh.HandleHTTPError(c, errorh.NewInvalidInputErrorf(1, "Error parsing request body: %s", err), w, r)
				return
			}

			// start parameter validation
			validationErrors := []errorh.FieldError{}

			year, fieldError := httpparser.ExtractNumber(r, "year", true)
			if fieldError != nil {
				validationErrors = append(validationErrors, *fieldError)
			}
			if len(validationErrors) > 0 {
				errorh.HandleHTTPError(c, errorh.NewInvalidInputErrorSpecific(0, validationErrors), w, r)
				return
			}
			// end of parameter validation

			// call business logic
			var result *Etappe
			result, err = service.createEtappe(c, year, etappe)
			if err != nil {
				errorh.HandleHTTPError(c, err, w, r)
				return
			}

			// write OK response body
			w.Header().Set("Content-Type", "application/json")
			json.NewEncoder(w).Encode(result)
		}
	}

	// addEtappeResults does the http handling for business logic method service.addEtappeResults
	func addEtappeResults(service *TourService) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			var err error

			c := context.Background()

			// read and parse request body
			var results EtappeResult
			err = json.NewDecoder(r.Body).Decode(&results)
			if err != nil {
				errorh.HandleHTTPError(c, errorh.NewInvalidInputErrorf(1, "Error parsing request body: %s", err), w, r)
				return
			}

			// start parameter validation
			validationErrors := []errorh.FieldError{}

			year, fieldError := httpparser.ExtractNumber(r, "year", true)
			if fieldError != nil {
				validationErrors = append(validationErrors, *fieldError)
			}

			etappeUID, fieldError := httpparser.ExtractString(r, "etappeUid", true)
			if fieldError != nil {
				validationErrors = append(validationErrors, *fieldError)
			}
			if len(validationErrors) > 0 {
				errorh.HandleHTTPError(c, errorh.NewInvalidInputErrorSpecific(0, validationErrors), w, r)
				return
			}
			// end of parameter validation

			// call business logic
			err = service.addEtappeResults(c, year, etappeUID, results)
			if err != nil {
				errorh.HandleHTTPError(c, err, w, r)
				return
			}

			// write OK response body
			w.Header().Set("Content-Type", "application/json")
		}
	}

	// createCyclist does the http handling for business logic method service.createCyclist
	func createCyclist(service *TourService) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			var err error

			c := context.Background()

			// read and parse request body
			var cyclist Cyclist
			err = json.NewDecoder(r.Body).Decode(&cyclist)
			if err != nil {
				errorh.HandleHTTPError(c, errorh.NewInvalidInputErrorf(1, "Error parsing request body: %s", err), w, r)
				return
			}

			// start parameter validation
			validationErrors := []errorh.FieldError{}

			year, fieldError := httpparser.ExtractNumber(r, "year", true)
			if fieldError != nil {
				validationErrors = append(validationErrors, *fieldError)
			}
			if len(validationErrors) > 0 {
				errorh.HandleHTTPError(c, errorh.NewInvalidInputErrorSpecific(0, validationErrors), w, r)
				return
			}
			// end of parameter validation

			// call business logic
			var result *Cyclist
			result, err = service.createCyclist(c, year, cyclist)
			if err != nil {
				errorh.HandleHTTPError(c, err, w, r)
				return
			}

			// write OK response body
			w.Header().Set("Content-Type", "application/json")
			json.NewEncoder(w).Encode(result)

		}
	}

	// markCyclistAbondoned does the http handling for business logic method service.markCyclistAbondoned
	func markCyclistAbondoned(service *TourService) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			var err error

			c := context.Background()

			// start parameter validation
			validationErrors := []errorh.FieldError{}

			year, fieldError := httpparser.ExtractNumber(r, "year", true)
			if fieldError != nil {
				validationErrors = append(validationErrors, *fieldError)
			}

			cyclistUID, fieldError := httpparser.ExtractString(r, "cyclistUid", true)
			if fieldError != nil {
				validationErrors = append(validationErrors, *fieldError)
			}
			if len(validationErrors) > 0 {
				errorh.HandleHTTPError(c, errorh.NewInvalidInputErrorSpecific(0, validationErrors), w, r)
				return
			}
			// end of parameter validation

			// call business logic
			err = service.markCyclistAbondoned(c, year, cyclistUID)
			if err != nil {
				errorh.HandleHTTPError(c, err, w, r)
				return
			}

			// write OK response body
			w.Header().Set("Content-Type", "application/json")
		}
	}

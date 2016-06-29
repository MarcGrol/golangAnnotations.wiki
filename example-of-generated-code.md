    package tourdefrance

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
This file is a basic logger, which logs everything going on with the api.

every time anything needs to be logged for debugging we call
```golang
func Logger(inner http.Handler, name string) http.Handler
```

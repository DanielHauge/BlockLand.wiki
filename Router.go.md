This file, is storing the functionalities to do with the multiplex router that the API uses to route calls to different logic and doing it concurrently. (This file can be changed if change is wanted in the router.  

it contains 1 function  
```golang
func NewRouter() *mux.Router
```

which simply gives a new router for the API to use, it is using a gorillamux library.
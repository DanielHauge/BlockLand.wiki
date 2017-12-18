This file contains all the method for the API, what logic should be executed on which route. The routes points to these functions.  

Index simply shows basic user interface when called
```golang
func Index(w http.ResponseWriter, r *http.Request)
```
join initiate a discussion or add one to the que depending on the situation
```golang
func Join(w http.ResponseWriter, r *http.Request)
```
leave starts to close down a discussion
```golang
func UnJoin(w http.ResponseWriter, r *http.Request)
```
status returns all currently connected nodes and the current state of discussions and discussion ques
```golang
func Status(w http.ResponseWriter, r *http.Request)
```
GetChain asks another node for the current blockchain, usually called when the node calling this command is recently started up.
```golang
func GetChain(w http.ResponseWriter, r *http.Request)
```
GetQueue figures out what the nodes current position in the discussion que is.
```golang
func GetQueue(w http.ResponseWriter, r *http.Request)
```
constructs a json message for the simulator, so it knows what it's next move is.
```golang
func GetSimulationData(w http.ResponseWriter, r *http.Request)
```

This file handles the main method, which is the one getting called when the program starts. Here everything gets instanced and serialized. Examples would be starting up database, connections server and everything basicly.  

it gets launched with the following values
> // Args= 1: host, 2: Username, 3: Port

as it's started we use these variables to keep track of it's current status, as it needs other threads to be ready before it can start.  
```golang
var chainrequest = false
var initialized = false
var debugging = false

var wg sync.WaitGroup
```
it's start process is connected to multiple components which follow this flow  
![](https://github.com/DanielHauge/BlockLand/blob/master/Documentation/UML/SequenceDiagram1.png)  

It sets it's name and setup a semaphore lock for the Server component that it launches.
```golang
	Name = os.Args[2]
	wg.Add(1)
	DiscussionQueue = make(chan Discussion, 10)
	log.Println("Initializing P2P Server")
	go server()
```
Depending on the host address, it'll either connect to a new network with this.
```golang
if os.Args[1]!="127.0.0.1"{
		chainrequest = true
		go introduceMyself(os.Args[1]);
		log.Println("Connecting to peers")
	}
```
or create it's own network with this.
```golang
	log.Println("I'm the first peer on the network, therefor will not introduce myself")
	BlockChain = NewBlockChain()
	log.Println("I'm finished! Mining first block")
	initialized = true
	wg.Done()
```
Once done it's ready for action.
```golang
	log.Println("Initiazling API")
	router := NewRouter()
	log.Fatal(http.ListenAndServe(":8080", router))
	log.Println("DONE [x]")
```

This file contains all the functions for handling the business logic of a queuing system.

first a struct:

```golang
type QueueStatus struct {
	Queue []string `json:"queue"`
	Queuenumber int `json:"queuenumber"`
}
```

This struct can be serialized and deserialized with json:

```golang
func DeserializeQueue(obj []byte) QueueStatus
```
```golang
func (qs QueueStatus) Serialize() []byte
```

A quick and easy way to create new queuestatus

```golang
func CreateQueueStatus(queue []string, queuenumber int) (QS QueueStatus){
	QS = QueueStatus{Queue:queue, Queuenumber:queuenumber}
	return
}
```

Then there is an elaborate function to construct the queue from the blockchain, it will add, remove, add, remove and do all the neccesary actions from all the history of the blockchain to figure out the current status of the queue.

```golang
func ConstructQueue() []string
```

This function uses alot of helper functions:

```golang
func IsUserAllreadyInQueue(array []string, user string) bool
```

```golang
func reverseArray(array []string) []string
```

```golang
func LeaveQueue(array []string, user string) []string
```

```golang
func InQueue() bool
```
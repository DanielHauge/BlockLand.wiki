The simulator program is a standalone system we implemented, to make the system automatically do work without user interaction, it has functionality to check the current state of discussions, and makes join calls on randomly selected nodes to simulate activity.

### Main
Main starts up random numbers for it's random behavior, and proceed to wait 2 mins before it starts it's process, since all the nodes have a startup period.
```golang
var RandBool *rand.Rand
var RandTime *rand.Rand

func main() {
	log.Println("Waiting 120 seconds before starting!")
	for i:=120; i>0;i--  {
		log.Println(strconv.Itoa(i)+" Seconds untill start")
		time.Sleep(time.Second)
	}
	log.Println("Starting Simulations!")

	source := rand.NewSource(0)
	BoolsSource := rand.New(source)
	RandBool = BoolsSource

	source2 := rand.NewSource(int64(time.Now().Second()))
	SleepSource := rand.New(source2)
	RandTime = SleepSource
```
it then proceed to start it's simulation on all known nodes, using the same random seed to keep it's random factor evenly, given mechanical random isn't truly random.
```golang
	go startSimulation("http://Node1:8080")
	time.Sleep(time.Second*5)
	go startSimulation("http://Node2:8080")
	time.Sleep(time.Second*10)
	go startSimulation("http://Node3:8080")
	time.Sleep(time.Second*10)
	go startSimulation("http://Node4:8080")
	time.Sleep(time.Second*10)
	go startSimulation("http://Node5:8080")
	time.Sleep(time.Second*10)
	go startSimulation("http://Node6:8080")
	time.Sleep(time.Second*10)
	startSimulation("http://Node7:8080")
}
```
### Simulator
the simulator is the main component that handles all logic and actions in the system.  

Simulator has 2 data structures for communication with the blockland nodes.
```golang
type Simulation struct {
	url string
	username string
	status string
	questatus QueueStatus
}


type QueueStatus struct {
	Queue []string `json:"queue"`
	Queuenumber int `json:"queuenumber"`
}
```
it contains one function
```golang
func startSimulation(url string)
```
which starts out with the simulator asking if the node it's connected with is in a discussion or not, and if it's not it'll proceed to randomly decide if it ask the node to start a discussion.
```golang
inque := false
	SimulationsStatus := simulateCheckStatusInQueue(url)
	if SimulationsStatus.Queuenumber!=0{
		inque = true
	}

	for {

		SimulationsStatus = simulateCheckStatusInQueue(url)
		time.Sleep(time.Duration(2)*time.Second)
		if (SimulationsStatus.Queuenumber == 0&&!inque){
			/*
			WAS NOT IN QUEUE!
			 */

			if RandBool.Intn(2) != 0{
				/*
				50 % Chance to join queue
				 */
				 inque = true
				simulateJoinQueue(url)
				log.Println("I decided to join queue")

			}else {
				/*
				50 % chance to not join queue
				 */

				log.Println("I decided to not join queue yet - btw I'm: "+url)

			}
```
however if it was in a discussion it'll roll the dice in asking it to unjoin, practically leaving the discussion and terminating that discussion.
```golang
else if SimulationsStatus.Queuenumber != 0 &&inque{
			/*
			WAS IN QUEUE
			 */

			if RandBool.Intn(2) != 0{

				/*
				50 % Chance
				 */
				if RandBool.Intn(2) != 0{
					/*
					25 % Chance to Unjoin queuue
					 */
					simulateRemoveFromQueue(url)
					inque = false
					log.Println("OOOOOOHHH i decided to remove myself from the queue!")

				}else {

					/*
					25% to do	Nothing
					 */
					log.Println("I was in queue, but decided not to leave!")

				}



			}
```
if none applies it just update it's current status
```golang
else {
			log.Println("oohh what happens?")
			log.Println(inque)
			log.Println(SimulationsStatus.Queuenumber)
		}
```
and proceed to wait to allow other simulators to have a chance at doing actions without being disruptive to eachother.
```golang
	rand.Seed(time.Now().UnixNano())
	timeInt := random(50000,130000)
	log.Println("Time to sleep! for "+strconv.Itoa(timeInt)+" Miliseconds! - Btw i'm: "+url)
	time.Sleep(time.Duration(timeInt)*time.Millisecond)
```
### SimulatorAction
The last component is the simulatoraction which dictates what possible actions the simulator has access to.  

This function allows the simulator to make it's node start a discussion
```golang
func simulateJoinQueue(url string)
```
this function allows the simulator to make it's node leave it's current discussion
```golang
func simulateRemoveFromQueue(url string)
```
???
```golang
func simulateAnswerToOffer(answer bool) bool
```
This function is currently unused
```golang
func simulateMoveOut(url string) string
```
this function allows the simulator to ask for the nodes current status
```golang
func simulateCheckStatusInQueue(url string) QueueStatus
```

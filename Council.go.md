This file contains everything that controlls the council logic.

It has alot of variables to figure out the state of the discussion:

```golang
var (
	DiscussionQueWasNotFull bool
	DiscussionInSession bool
	DiscussionSpeaker string
	DiscussionTopic string
	DiscussionSpeakerPort string
	DiscussionQueue chan Discussion
	DiscussionAgreement map[string]bool
	DiscussionParticipants []string
	DiscussionBlock *ProofOfWork
)
```

A discussion struct aswell:

```golang
type Discussion struct {
	Data string
	owner string
}
```

It has 1 function to start a discussion and 1 to put a discussion into a queue and 2 functions to end a discussion.

```golang
func PutDiscussionInQueue(dis Discussion){
	DiscussionQueue<- dis
}
```

This function is basicly just putting a discussion in a buffered channel which we use as a queue for disucssions.

```golang
func StartDiscussion(dis Discussion)
```

This is the most elaborate function is the entire node. It will follow a very strict flow which can be seen below:

![https://raw.githubusercontent.com/DanielHauge/BlockLand/master/Documentation/NEW_BlocklandCouncilMeetingFlow.png](https://raw.githubusercontent.com/DanielHauge/BlockLand/master/Documentation/NEW_BlocklandCouncilMeetingFlow.png)

Besides this, it has 2 functions to end a discussion:

```golang
func EndDiscussion()
```

This one ends the discussion in a succesfull manner, and saves the discussion block to the blockchain and erased and clears out all discussion states and makes everything ready for next discussion.

```golang 
func AbourtDiscussion()
```

This is for when something goes wrong. It will prematurely tell everyone to stop the discussion and stop what they are doing and reset everything back to normal without saving block to the chain. This is like a veto system.

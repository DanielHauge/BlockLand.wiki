This go file handles everything that has to do with evaluating a block to adding to the chain.

It has 2 functions.

```golang
func EvaluateProposition(block *Block, user string)
```
This function evaluate the block to see if it is a valid block to be added. (Is the action legal).

Another function is:

```golang
func CountVotes(who string, answer string)
```
This function is for the speaker to count the votes comming in.
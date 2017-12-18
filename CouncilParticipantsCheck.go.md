This file, has all the functions for participants checking logic.

The speaker uses these functions:

```golang
func CountCouncilMembersDecision() int
```
To check if everyone agrees. And:

```golang
func HeadCount(who string, answer string, users []string)
```
To register people to the session.

The participants and speaker use these functions:

```golang
func DoesUserExist(name string, strings []string) bool 
```
This is used to check if user exist in a array.

```golang
func CrossCheckList(list1 []string, list2 []string) bool
```

This is used to crosschecking the list, if the users are the same in the lists.

```golang
func ShareMyFellowPeeps(speaker string, speakersUsernames []string, speakerport string)
```

This is a function for sharing the nodes connected peers.
This file has everything that has to do with the messages that is being sent over tcp between nodes.

Here is the format / struct of a meeesage:

```golang
type Message struct {
	Kind string
	Username string
	IP string
	MSG string
	Usernames []string
	IPs []string
	Block []byte
}
```

- A quick and dirty way to instanciate a struct of a message:

```golang
func createMessage(Kind string, Username string, IP string, MSG string, Usernames []string, IPs []string) (msg *Message) {
	msg = new(Message)
	msg.Kind = Kind
	msg.Username = Username
	msg.IP = IP
	msg.MSG = MSG
	msg.Usernames = Usernames
	msg.IPs = IPs

	return
}
```

- And then some methods which a message struct can call.

```golang
func (msg *Message) send_all()
```
>- This one sends the message to all connections.

```golang
func (msg *Message) sendPrivate(receiver string)
```
>- Sends only to the username which is provided

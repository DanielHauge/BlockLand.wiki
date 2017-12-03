This file handles everything to do with Proof-Of-Work principle of Blocks. This includes, Mining of blocks and Inspection.

It contains a constant: 
```golang
const targetBits = 24
```
Which controlls requirements for the proof of work.

A function to be called from a specific proof of work to be prepared for mining, it requires a start nounce.
```golang
func (pow *ProofOfWork) SetupMineCart(nounce int) []byte
```

A quick and dirty function for converting large int64 integers to hexidecimal byte arrays using the fmt library in go
```golang
func IntToHex(i int64) []byte {
	hex := fmt.Sprintf("%x", i)
	return []byte(hex)
}
```
A mining function that will return the nounce and the known good hash
```golang
func (pow *ProofOfWork) Mine() (int, []byte)
```

Lastly a inspect proof of work function.

```golang
func (pow *ProofOfWork) InspectGemCarat() bool 
```

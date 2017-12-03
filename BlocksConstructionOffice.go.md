This file handles everything to do with individual blocks, such as creation handling and more.

It has 2 data struct which is the struct of a Block, and a proof of work certificate.

```golang
type Block struct {
	Timestamp		int64
	Data 			[]byte
	PrevBlockHash 	[]byte
	Hash			[]byte
	Nounce			int
}
```
The block has 2 functions which it can be called with. Which are
```golang
func (b *Block) Serialize() []byte
```
A function to serialize block to a byte array with json encoding.

```golang
func Deserialize(d []byte) *Block
```
And a function to deserialize block to a variable with json decoding.

A function to generate new block
```golang
func NewBlock (data string, preBlockHash []byte) *Block
```

A function to birth first block of a chain
```golang
func BirthFirstBlock() *Block {
	return NewBlock("Genesis Block", []byte{})
}
```
-------------
It also has a struct for Proof of work

```golang
type ProofOfWork struct {
	block *Block
	target *big.Int
}
```

And a function for generating these proof of works. This ofcause needs to be called from a block, since its a specific block the proof should be generated with.

```golang
func GenerateProofOfWork(b *Block) *ProofOfWork
```
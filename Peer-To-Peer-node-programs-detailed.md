## Go files overview

- [[Main.go]]
>- This file handles the main method, which is the one getting called when the program starts. Here everything gets instanced and serialized. Examples would be starting up database, connections server and everything basicly.

#### Api functionalities

- [[Router.go]]
>- This file, is storing the functionalities to do with the multiplex router that the API uses to route calls to different logic and doing it concurrently. (This file can be changed if change is wanted in the router.

- [[Routes.go]]
>- This is the file which stores all possible routes / end points which can be called. (change or add here to edit all possible routes the api has)

- [[Logger.go]]
>- This file is a basic logger, which logs everything going on with the api.

- [[Handlers.go]]
>- This file contains all the method for the API, what logic should be executed on which route. The routes points to these functions.

#### Peer to Peer network functionalities

- [[Messages.go]]
>- This file, has structs functions to do with messages between nodes. The data, how it gets sent.

- [[PeersControllCenter.go]]
>- This file contains all the logic behind setting up a peer to peer network and everything regarding peer to peer.

- [[PeerCommunicationsProtocol.go]]
>- This handles routes and what should happens depending on different messages being sent between nodes.

#### Democracy Council
- [[Council.go]]
>- This file contains the main council data and methods for handling a council
- [[CouncilParticipantsCheck.go]]
>- This handles functions for constructing a Council and agreeing on participants
- [[CouncilPropositionProtocol.go]]
>- This handles how the participants of the council agree upon a new block and such.

#### Block Chain Functionalities

- [[BlockChain HQ.go]]
>- This file contains everything to do with blockchain as a whole, and the whole controlling of the blockchain (This has BoltDB implementations aswell, for storing the blockchain)

- [[BlocksConstructionOffice.go]]
>- This file handles everything to do with individual blocks, such as creation handling and more.

- [[MinersGuild.go]]
>- This file handles everything to do with Proof-Of-Work principle of Blocks. This includes, Mining of blocks and Inspection.

#### Monitoring

- [[Prom.go]]
>- This file contains everything that has to do with prometheus metrics

#### Business logic (Queue system)

- [[QueueHQ.go]]
>- This file contains the functions and logic for handling the queue system.
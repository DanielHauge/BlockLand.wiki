# Welcome!

This is the API which act as a interface to interact with a node in our BlockLand system

This api will accepts the following calls:

## Join

This call will initialize a proposition for the nodes owner to join the queue.

- Route: /join
- Method type: GET

## Unjoin

This call will initialize the owner of the node to leave the queue

- Route: /unjoin
- Method type: GET

## Status

This call will return the status: Queue status (In queue: with a number, out of queue), discussion things and more.

- Route: /status
- Method type: GET

## Get Chain

This call will iterate the whole chain and post this

- Route: /chain
- Method type: GET

## Get queue

This call will construct the queue from the blockchain and display the queue.

- Route: /queue
- Method type: GET

## Get Simulation data

this call will be mostly called from the simulator, which gets the data to work. But everyone can call it to see the data. (It is just json version of queue)

- Route: /sim
- Method type: GET
# Welcome!

This is the API which act as a interface to interact with a node in our BlockLand system

This api will accepts the following calls:

## Help

This call will show what calls can be made to the API

- Route: /
- Method type: GET

## Join

This call will initialize a proposition for the nodes owner to join the queue.

- Route: /join
- Method type: GET

- Example of return:

```Proposition has been made, and you will join the queue```

or

```Proposition has been denied, you are allready in the queue```

## Unjoin

This call will initialize the owner of the node to leave the queue

- Route: /join
- Method type: DELETE

- Example of return:

```Proposition has been made, and you will leave the queue```

or

```Proposition has been denied, you are not in the queue```

## Status

This call will return the status: Queue status (In queue: with number, out of queue), and more

- Route: /status
- Method type: GET

- Example of return:

```Owner: <ownername>, Queue Status: In queue at position (5)```

## Answer

This call is to Confirm answer, the user will have to answer yes or no.

- Route: /answer
- Method type: POST
- Accepts Json & text/plain Syntax:

```{"answer": <bool>}```

- Example:

```{"answer": true}```

- Return of Example:

``` Succesfully transfered contract to you. ```

or

``` You denied the contract, you will hereby be forced to leave the queue. ```

## Move out

This call will initialize the owner of the node to move out and begin a contract transfer

- Route: /moveout
- Method type: GET

- Example of return:

``` You have moved out and released the contract for other peers ```

or 

``` You do not currently have a contract, therfore the proposition has been denied ```

## Get Chain

This call will iterate the whole chain and post this

- Route: /chain
- Method type: GET


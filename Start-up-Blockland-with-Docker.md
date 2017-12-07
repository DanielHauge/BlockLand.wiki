- Start up a Digital Ocean Droplet
- SSH into the droplet
- Clone this project from GitHub
- Install docker and docker-compose in one line:

```wget -O - https://bit.ly/docker-install | bash```
- Run the command 

```cd BlockLand```

```docker build -t p2ptest:2 PeerToPeer/.```
- Run the command 

```cd PeerToPeer```

```docker-compose up```
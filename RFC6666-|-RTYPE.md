# RFC 6666 | RTYPE

## Introduction
This protocol has been created as the official rfc for the R-TYPE project.
R-TYPE is a 3rd year student project in Epitech.
This protocol should help you understand the logics behind our network system.

## Our architecture

Our Network architecture is a basic client/server interaction protocol, it combines TCP for connection to the server, and UDP for game related interactions.

## R-TYPE TCP protocol

as told just before, all the communications between the server and the client before the game start are done through TCP protocol. We made that choice because we need to have a great degree of verification going when a client connects to the server (we don't want intruders to easily connect to the server).

### TCP payload (general view)

Every transmission done with the RFC6666 protocol will require a payload containing these 3 elements:

      ACTION_TYPE ACTION;
      int BODY_SIZE;
      void *BODY;

* Where ACTION is the action that is requested to process BODY data
* BODY_SIZE is the size in bytes of BODY
* and BODY is the data to be processed (considering ACTION_NAME corresponds to a process on the endpoint)

To send a payload, each packet has to be written on the TCP socket in this order: ACTION_NAME, BODY_SIZE, BODY.

ACTION corresponds to an ACTION_TYPE, Which can be one of those :

         enum ACTION_TYPE {
            OK,
            KO,
            CONNECT,
            CREATE_LOBBY,
            LIST_LOBBIES,
            JOIN_LOBBY,
            JOINED_LOBBY,
            START_GAME
         };

in order to receive a payload, you have to read the 4 first bytes (ACTION), then read the 4 following bytes (BODY_SIZE) and finally read the BODY_SIZE bytes long BODY.

### TCP payload ORDERS AND ANSWERS

## Connection to the server

In order to play the game on the network, you have to connect to the server that maintains the lobbies.

         ACTION == CONNECT
      BODY_SIZE == PLAYER'S NAME length (in bytes)
           BODY == PLAYER'S NAME

the server responds with a 4 bytes TCP payload that resumes in :

            SUCCESS -------->  ACTION == OK 
            FAILURE -------->  ACTION == KO

## Connection to the lobby

When you are connected to the server, you are now able to create, join or list a lobby :

### create lobby

The Client chooses the lobby's name, by default it is "R-TYPE SERVER"

         ACTION == CREATE_LOBBY
      BODY_SIZE == LOBBY'S NAME length (in bytes)
           BODY == LOBBY'S NAME ("R-TYPE SERVER" by default)

the server responds with a 4 bytes TCP payload that resumes in :

            SUCCESS -------->  ACTION == OK 
            FAILURE -------->  ACTION == KO

### join lobby



[.....]

### R-TYPE UDP protocol

After the connection between the server and the client is done, the game launches and an other protocol takes action. The UDP protocol. It permits faster transmissions which is ideal for a game like ours, but at the cost of potential lost of packets which should be resolved by interpolation.

## UDP Player Events

One of the main advantages that provides our architecture is the unnecessary need for sprite streaming. We don't need to send to the client the position of every part of the game at each ticks, because both the server and the client have pretty much the same engine. So, when a client performs an action, like a Key-Press, this action is sent to all of the Client so that they can run the consequences of that event through their own game logic. The server which is between all the clients, gets that event and tries to predict what the consequences of that event should be. It then sends the expected game data to all clients so that they can adjust.

### UDP payload (player events)

The client can send 3 types of events to the server as listed below, at every event the client has to send to the server a payload containing informations about the event. The payload begins with the EVENT type on 4 bytes (the same way as ACTION in the TCP protocol).

The Client Generated Events can be :

         enum EVENT {
            UP,
            RIGHT,
            DOWN,
            LEFT,
            SHOT,
            QUIT
         };

THE UP, RIGHT, DOWN, LEFT EVENTS :

         Those events are movement related, it is only 4 bytes long. 

THE SHOOT EVENT :

         The server is authoritative, so we don't need to send the player
         position in order for the shooting to happen.
         this event is only 4 bytes long.

THE QUIT EVENT :

         The client may choose to quit the game, this event lets the server
         know that this connection disruption is definitive

## UDP Server Instructions

In our game network architecture, the server is authoritative, meaning he always has the last word to what is happening in the game. When he receives the Player EVENTS (as listed before) he transmits the event to the other clients, and also sends some payload to make sure every client connected to the game on the same server has the same version of the game (sprites positions, velocity, health...).

### UDP payload (player events)

?????????????


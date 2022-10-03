# RFC 6666 | RTYPE

## Introduction
This protocol has been created as the official rfc for the R-TYPE project.
R-TYPE is a 3rd year student project in Epitech.
This protocol should help you understand the logics behind our network system.

## Our architecture

Our Network architecture is a basic client/server interaction protocol, it combines TCP for connection to the server, and UDP for game related interactions.

## R-TYPE TCP protocol

as told just before, all the communications between the server and the client before the game start are done through TCP protocol. We made that choice because we need to have a great degree of verification going when a client connects to the server (we don't want intruders to easily connect to the server).

### TCP payload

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
            LIST,
            CONNECT,
            CONNECTED
         };

in order to receive a payload, you have to read the 4 first bytes (ACTION), then read the 4 following bytes (BODY_SIZE) and finally read the BODY_SIZE bytes long BODY.

### UDP payload

After the connection between the server and the client is done, the game launches and an other protocol takes action. The UDP protocol. It permits faster transmissions which is ideal for a game like ours, but at the cost of potential lost of packets which should be resolved by interpolation.

## UDP Player Events

One of the main advantages that provides our architecture is the unnecessary need for sprite streaming. We don't need to send to the client the position of every part of the game at each ticks, because both the server and the client have pretty much the same engine. So, when a client performs an action, like a Key-Press, this action is sent to all of the Client so that they can run the consequences of that event through their own game logic. The server which is between all the clients, gets that event and tries to predict what the consequences of that event should be. It then sends the expected game data to all clients so that they can adjust.

The Client Generated Events can be :

         enum EVENT {
            X-DIRECTION,
            Y-DIRECTION,
            SHOOT,
            QUIT
         };



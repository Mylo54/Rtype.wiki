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

      * Where ACTION_NAME is the action that is requested to process BODY data
      * BODY_SIZE is the size in bytes of BODY
      * and BODY is the data to be processed (considering ACTION_NAME corresponds to a process on the endpoint)

To send a payload, each data MUST be written on the TCP socket in this order: ACTION_NAME, BODY_SIZE, BODY.

ACTION corresponds to an ACTION_TYPE, Which can be one of those :

         enum ACTION_TYPE {
            OK,
            KO,
            LIST,
            CONNECT,
            CONNECTED
         };

      To receive a payload, you MUST read the 4 first bytes
      (corresponding to the ACTION_NAME data), then read the 4 following
      bytes (corresponding to the BODY_SIZE) and then read the BODY_SIZE
      bytes long body.



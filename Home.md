# Ekko Server

Ekko is a service that enables developers to push and receive events (or messages) using various protocols. The protocols supported are:

* MQTT
* COAP
* STOMP
* Rest
* WebSocket (both raw and over MQTT)
* Socket.IO (raw)

## Event

All messages in ekko are events. Every event has a set of properties:

* app (application key)
* type (type of events - can be separated by dots) 
* timestamp (when event was submitted)
* payload (event payload)

## MQTT 

When publishing an event to a topic `123/a/b/c` we map this to `app = 123` and `type = a.b.c`. Also, when subscribing to a topic with wildcard `123/a/#` we map this to `123/a.#`.

## Rest

Publishing an event using rest is a POST message to `/event/123/a.b.c`.


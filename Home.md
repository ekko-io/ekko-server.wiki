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
* channel (channel name)
* type (type of event) 
* timestamp (when event was submitted)
* payload (event payload)

## MQTT 

When publishing an event to a topic `123/a/b` we map this to `app = 123`, `channel = a` and `type = b`. Also, when subscribing to a topic with wildcard `123/a/#` it's subscribing to `app = 123` and `channel = a`.

## Rest

Publishing an event using rest is a POST message to `/event/123/a/b`.


# Ekko Server

Ekko is a service that enables developers to push and receive events (or messages) using various protocols. The protocols supported are:

* MQTT
* COAP
* STOMP
* Rest
* WebSocket (both raw and over MQTT)
* Socket.IO (raw)

## Authentication

All requests are authenticated by using a app-key. This key is bound to an application, permissions and channel set (regular expression).

## Message

A message has the following properties:

* app (application key)
* channel (channel name - can be any pattern)
* timestamp (when event was submitted)
* payload (message payload)

## MQTT 

When publishing a message to a topic `a/b` we map this to `channel = a.b`. Also, when subscribing to a topic with wildcard `a/#` it's subscribing to `channel = a.#`.

## Rest

Publishing a message using rest is a POST message to `/message/a/b`.

## Endpoints

* mqtt.ekko.io -> MQTT protocol (and WS alternative)
* rt.ekko.io   -> Real-time protocol (websocket)
* rest.ekko.io -> Rest API



# 03 - Quality of Service (QoS) & Advanced Features

MQTT provides several features to handle network instability and device disconnections gracefully.

## Quality of Service (QoS)
QoS dictates the guarantee of message delivery. MQTT offers three levels:

### QoS 0: At most once (Fire and Forget)
- The message is sent once and no acknowledgment is expected.
- It might be lost if the network drops.
- **Best for:** High-frequency, non-critical data (e.g., sending temperature every second).

### QoS 1: At least once
- The message is guaranteed to be delivered, but it might be delivered multiple times.
- The sender stores the message until it receives a `PUBACK` (Publish Acknowledgment) from the receiver. If no ACK is received, it sends it again.
- **Best for:** Important data where duplicates can be handled by the application (e.g., "door opened" event).

### QoS 2: Exactly once
- The highest level of service, guaranteed to be delivered exactly once.
- Uses a 4-step handshake (`PUBLISH`, `PUBREC`, `PUBREL`, `PUBCOMP`).
- It is the slowest QoS level due to the network overhead.
- **Best for:** Critical systems where duplicates are unacceptable (e.g., billing systems, critical commands like "dispense medication").

## Retained Messages
Normally, if a publisher sends a message to a topic and no one is subscribed, the message is discarded. 
If the publisher sets the **Retain Flag** to `True`, the broker will store the *last* message sent on that topic. 
When a new client subscribes to that topic, it immediately receives the retained message.

- **Use case:** Storing the current state of a device (e.g., is the light currently ON or OFF). New clients immediately know the state without waiting for the next update.

## Last Will and Testament (LWT)
Networks are unpredictable, and devices can lose connection without warning. LWT is a mechanism to notify other clients when a device disconnects ungracefully.

When a client connects, it can tell the broker: 
*"If I disconnect unexpectedly, publish this specific message to this specific topic."*

- **Use case:** A sensor connects and sets its LWT to publish "OFFLINE" to the topic `sensors/status/sensor1`. While running, it occasionally publishes "ONLINE". If the power goes out, the broker realizes the connection dropped and publishes the "OFFLINE" LWT message.

## Keep Alive
The `Keep Alive` is a time interval specified by the client during connection. It represents the maximum time allowed between messages from the client.
If a client has nothing to send, it must send a tiny `PINGREQ` message. If the broker doesn't receive anything within 1.5x the Keep Alive interval, it assumes the client is dead, closes the connection, and triggers the LWT.

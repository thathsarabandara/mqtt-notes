# 02 - Core Concepts & Architecture

To master MQTT, you need to deeply understand its core components.

## 1. The MQTT Broker
The broker is the heart of any MQTT deployment. Its primary responsibilities are:
- Receiving all messages from publishers.
- Filtering messages based on topics.
- Distributing messages to subscribed clients.
- Managing client connections, authentication, and authorization.
- Storing messages for offline clients (if requested).

Popular brokers: **Mosquitto** (lightweight/open-source), **EMQX**, **HiveMQ**, **AWS IoT Core**.

## 2. MQTT Clients
An MQTT client is any device (from a tiny Arduino to a massive cloud server) that runs an MQTT library and connects to a broker. 
A client can be a **Publisher**, a **Subscriber**, or **both**.

## 3. Topics
Topics are the routing mechanism in MQTT. They are plain strings separated by forward slashes (`/`), representing a hierarchy.
Example: `home/livingroom/temperature`

**Important rules for topics:**
- Topics are case-sensitive (`home` is different from `Home`).
- Topics must contain at least one character and can include spaces (though not recommended).
- You do NOT need to create topics in advance. A broker creates them on the fly when a message is published to them.

## 4. Topic Wildcards
Wildcards allow a subscriber to subscribe to multiple topics simultaneously. They can only be used by subscribers, never by publishers.

### Single-Level Wildcard (`+`)
Matches exactly one topic level.
- Subscription: `home/+/temperature`
- Matches: `home/livingroom/temperature`, `home/kitchen/temperature`
- Does NOT match: `home/livingroom/couch/temperature`

### Multi-Level Wildcard (`#`)
Matches multiple topic levels. It must be the last character in the topic string.
- Subscription: `home/#`
- Matches: `home/livingroom`, `home/livingroom/temperature`, `home/kitchen/fridge/status`

## 5. Clean Session (Persistent Sessions)
When a client connects to the broker, it specifies a `clean_session` flag.
- **Clean Session = True**: The broker stores no state for the client. When it disconnects, all its subscriptions are lost.
- **Clean Session = False (Persistent Session)**: The broker stores the client's subscriptions. If the client disconnects and reconnects later, it will still be subscribed. Furthermore, the broker will queue QoS 1 and QoS 2 messages for the client while it is offline and deliver them when it reconnects.

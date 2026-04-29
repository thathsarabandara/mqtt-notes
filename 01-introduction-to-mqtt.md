# 01 - Introduction to MQTT

## What is MQTT?
MQTT (Message Queuing Telemetry Transport) is a lightweight, publish-subscribe network protocol that transports messages between devices. It is designed specifically for connections with remote locations where a "small code footprint" is required or the network bandwidth is limited. Originally developed by IBM in 1999, it is now an open standard maintained by OASIS.

## Why use MQTT?
- **Lightweight & Efficient**: MQTT messages have a very small overhead (as small as 2 bytes), making it ideal for constrained devices (like IoT sensors) and low-bandwidth, high-latency networks.
- **Bi-directional Communication**: Allows messaging from device to cloud and cloud to device seamlessly.
- **Reliable Message Delivery**: Features Quality of Service (QoS) levels to ensure message delivery even in unreliable networks.
- **Scalable**: The publish-subscribe model scales to millions of connected devices easily.

## The Publish/Subscribe Model
Unlike traditional client-server architecture (like HTTP) where a client explicitly requests data from a server, MQTT uses a **Publish/Subscribe** pattern.

In this model, the sender (Publisher) and the receiver (Subscriber) never talk to each other directly. In fact, they don't even need to know each other exists. 
The communication is handled by a central server called the **MQTT Broker**.

- **Publisher**: A client that sends a message to a specific topic.
- **Subscriber**: A client that listens to a specific topic to receive messages.
- **Broker**: The central hub that receives all messages, filters them, and routes them to the correct subscribers.

## Typical Use Cases
- IoT Smart Home devices (thermostats, smart bulbs)
- Telemetry data from remote sensors (temperature, pressure, etc.)
- Real-time messaging applications (like WhatsApp or Facebook Messenger, which use modified versions of MQTT)
- Industrial IoT (monitoring factory equipment)

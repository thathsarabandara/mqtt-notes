# 04 - Security and Best Practices

Since MQTT is widely used in IoT, security is extremely critical. By default, MQTT sends data in plain text, making it vulnerable to sniffing.

## 1. Authentication (Who are you?)
Always require clients to authenticate before connecting.
- **Username/Password**: The simplest method. Clients provide a username and password in the MQTT `CONNECT` packet.
- **Client Certificates (mTLS)**: Much stronger than passwords. Each device is flashed with an X.509 certificate, and the broker verifies the certificate during the TLS handshake. This is the standard for enterprise IoT (like AWS IoT).

## 2. Authorization (What can you do?)
Once a client is authenticated, you must control what topics they can publish or subscribe to. This is typically done using **Access Control Lists (ACLs)** on the broker.
- Example: Sensor A can only publish to `sensors/A/data` and cannot subscribe to `sensors/B/data`.

## 3. Encryption (TLS / SSL)
Always use TLS/SSL encryption for MQTT connections (usually on port 8883 instead of the default unencrypted port 1883).
- TLS encrypts the entire connection, hiding the payload, the topics, and the username/passwords from packet sniffers.

## 4. Best Practices for MQTT Applications
- **Use meaningful topic names**: Avoid generic topics. Structure them logically: `[application]/[site]/[device_id]/[metric]` (e.g., `smarthome/livingroom/thermostat1/temperature`).
- **Never start topics with a slash (`/`)**: E.g., `/home/temp`. This creates an empty top-level topic which adds unnecessary overhead.
- **Avoid spaces in topics**: Stick to alphanumeric characters, hyphens, and underscores.
- **Keep payloads small**: JSON is popular, but for highly constrained devices, consider binary formats like Protocol Buffers or CBOR.
- **Use LWT for device status tracking**: Always use Retained Messages combined with LWT to track if a device is online or offline.

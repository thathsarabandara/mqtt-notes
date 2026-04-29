# 05 - Practice Project: Virtual Smart Home

Now that you've learned the theory, let's build a simple Python project that demonstrates **Pub/Sub, QoS, Retained Messages, and LWT**.

We will create two scripts:
1. **Sensor (Publisher)**: Simulates a smart thermostat.
2. **Dashboard (Subscriber)**: Listens to the thermostat data and its online/offline status.

### Prerequisites
You need Python installed. Install the `paho-mqtt` library:
```bash
pip install paho-mqtt
```

We will use the free public HiveMQ broker (`broker.hivemq.com`).

---

### Step 1: Create the Sensor (`sensor.py`)

This script acts as our IoT device.

```python
import paho.mqtt.client as mqtt
import time
import random
import json

BROKER = "broker.hivemq.com"
PORT = 1883
DEVICE_ID = "thermostat_998877"

TOPIC_TEMP = f"smarthome/{DEVICE_ID}/temperature"
TOPIC_STATUS = f"smarthome/{DEVICE_ID}/status"

def on_connect(client, userdata, flags, rc):
    print(f"Connected to broker with result code {rc}")
    
    # Send an ONLINE status as a retained message
    client.publish(TOPIC_STATUS, "ONLINE", qos=1, retain=True)
    print("Published ONLINE status")

client = mqtt.Client(client_id=f"sensor_{DEVICE_ID}")
client.on_connect = on_connect

# Set up Last Will and Testament (LWT)
# If this script crashes or network drops, broker will publish "OFFLINE" to TOPIC_STATUS
client.will_set(TOPIC_STATUS, "OFFLINE", qos=1, retain=True)

client.connect(BROKER, PORT, 60)
client.loop_start()

try:
    print("Starting sensor. Press Ctrl+C to simulate a sudden crash/disconnect...")
    while True:
        # Simulate temperature reading
        temp = round(random.uniform(20.0, 25.0), 1)
        payload = json.dumps({"temperature": temp, "unit": "C"})
        
        # Publish temperature
        client.publish(TOPIC_TEMP, payload, qos=0)
        print(f"Published: {payload}")
        
        time.sleep(3)
except KeyboardInterrupt:
    print("\nDisconnecting gracefully...")
    # Update status before disconnecting gracefully
    client.publish(TOPIC_STATUS, "OFFLINE (Graceful)", qos=1, retain=True)
    client.disconnect()
    client.loop_stop()
```

---

### Step 2: Create the Dashboard (`dashboard.py`)

This script listens for data using a wildcard.

```python
import paho.mqtt.client as mqtt

BROKER = "broker.hivemq.com"
PORT = 1883
DEVICE_ID = "thermostat_998877"

# Subscribe using wildcard to get everything under this device
TOPIC_SUBSCRIBE = f"smarthome/{DEVICE_ID}/#"

def on_connect(client, userdata, flags, rc):
    print(f"Connected to broker with result code {rc}")
    client.subscribe(TOPIC_SUBSCRIBE)
    print(f"Subscribed to {TOPIC_SUBSCRIBE}")

def on_message(client, userdata, msg):
    print(f"[{msg.topic}] QoS: {msg.qos} | Retained: {msg.retain} | Payload: {msg.payload.decode()}")

client = mqtt.Client(client_id="dashboard_app")
client.on_connect = on_connect
client.on_message = on_message

print("Connecting to broker...")
client.connect(BROKER, PORT, 60)

# Run forever
client.loop_forever()
```

---

### How to test:
1. Open a terminal and run the dashboard: `python dashboard.py`
   - You might see a retained message immediately if you've run the sensor before!
2. Open a second terminal and run the sensor: `python sensor.py`
   - You will see the dashboard receiving the "ONLINE" status and regular temperature updates.
3. Stop the sensor gracefully by pressing `Ctrl+C`.
   - The dashboard will receive "OFFLINE (Graceful)".
4. Start the sensor again. Let it send a few messages. Then, close the terminal window forcefully (or disconnect your internet/close the background process).
   - Wait a few seconds (up to 1.5x Keep Alive time), and the dashboard will suddenly receive the "OFFLINE" Last Will message, proving that the broker detected the crash!

### Congratulations!
You now have a solid foundational to expert-level understanding of MQTT and a working project to experiment with. 
Try expanding it by adding a QoS 2 command from the dashboard back to the sensor (e.g., changing a target temperature).

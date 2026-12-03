# Python MQTT Messaging

A minimal publish/subscribe demonstration using Eclipse Paho MQTT.

## Requirements

Python 3, paho-mqtt and network access to an MQTT broker.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/MQTT-Messaging-Python.git
cd MQTT-Messaging-Python
pip install -r src/requirements.txt
# Terminal 1
python src/subscriber.py
# Terminal 2
python src/publisher.py
```

## Features and usage

Both scripts use broker.hivemq.com:1883 and test/topic. The subscriber prints decoded payloads and topics; the publisher sends a greeting and disconnects. Stop the subscriber with Ctrl+C.

## Project structure

src/publisher.py — publishing; src/subscriber.py — subscription loop and callback; src/requirements.txt — dependencies.

## Limitations and development notes

The public broker and shared topic are unencrypted and unauthenticated. Do not send sensitive messages; choose a unique test topic or private broker. Delivery is not explicitly confirmed before disconnect. Paho callback API compatibility depends on version.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.

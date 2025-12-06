# Home Assistant Assignment - S.Harshita

**Name:** S.Harshita  
**Register Number:** 42120084  
**MQTT Topic used:** home/S.Harshita-2025/sensor

## Files
- `mqtt_sensors.py` - Python script that publishes temperature, humidity, and a light sensor value to MQTT.
- `screenshots/ha_sensor.png` - Screenshot of Home Assistant with sensors.
- `screenshots/mqtt_terminal.png` - Terminal showing mosquitto_sub or MQTT Explorer.
- `summary.pdf` - One-page PDF summary required for submission.
- `video_link.txt` - Unlisted YouTube link or path to video.

## How to run (brief)
1. Ensure Mosquitto broker is running on `localhost:1883`.
2. Edit `mqtt_sensors.py` to set `student_name`, `unique_id`, and `topic`.
3. Run: `python3 mqtt_sensors.py`
4. In Home Assistant, add MQTT sensors in `configuration.yaml` as described in assignment.

# mqtt_sensors.py
# REQUIRED: fill these fields before running
student_name = "S.Harshita"               
unique_id = "42120084"            
topic = "home/S.Harshita-2025/sensor"           
import json
import time
import socket
from paho.mqtt import client as mqtt_client

# MQTT broker settings (adjust if using remote broker)
broker = 'localhost'
port = 1883
username = None   # set if you created a broker user
password = None

client_id = f'client-{unique_id}-{int(time.time())}'

def connect_mqtt():
    def on_connect(client, userdata, flags, rc):
        if rc == 0:
            print("Connected to MQTT Broker!")
        else:
            print("Failed to connect, return code %d\n", rc)
    client = mqtt_client.Client(client_id)
    if username:
        client.username_pw_set(username, password)
    client.on_connect = on_connect
    client.connect(broker, port)
    return client

def publish_periodically(client):
    # Fixed example values as per assignment
    temperature = 25          # required
    humidity = 60             # required
    extra_sensor = 300        # example: light level (replace with your sensor of choice)
    hostname = socket.gethostname()

    while True:
        payload = {
            "student_name": student_name,
            "unique_id": unique_id,
            "host": hostname,
            "timestamp": int(time.time()),
            "temperature": temperature,
            "humidity": humidity,
            "light_lux": extra_sensor   # change key name to reflect your extra sensor
        }
        result = client.publish(topic, json.dumps(payload), qos=1)
        status = result[0]
        if status == 0:
            print(f"Published to {topic}: {payload}")
        else:
            print(f"Failed to publish to {topic}")
        time.sleep(5)  # publish every 5s; show live updates in demo

if __name__ == '__main__':
    mqtt_client = connect_mqtt()
    mqtt_client.loop_start()
    try:
        publish_periodically(mqtt_client)
    except KeyboardInterrupt:
        print("Exiting...")
        mqtt_client.loop_stop()
        mqtt_client.disconnect()

mqtt:
  broker: "localhost"   # or broker IP
  port: 1883

sensor:
  - platform: mqtt
    name: "Assignment Temperature"
    state_topic: "home/yourname-2025/sensor"
    value_template: "{{ value_json.temperature }}"
    unit_of_measurement: "°C"
    unique_id: "temp_{{ unique_id }}"

  - platform: mqtt
    name: "Assignment Humidity"
    state_topic: "home/yourname-2025/sensor"
    value_template: "{{ value_json.humidity }}"
    unit_of_measurement: "%"
    unique_id: "hum_{{ unique_id }}"

  - platform: mqtt
    name: "Assignment Light"
    state_topic: "home/yourname-2025/sensor"
    value_template: "{{ value_json.light_lux }}"
    unit_of_measurement: "lux"
    unique_id: "light_{{ unique_id }}"

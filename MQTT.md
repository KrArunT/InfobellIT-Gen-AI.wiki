## Topics, Data: (Publishers) (Loadgen)
* mi210/llama3.2-1b: {"TTFT": "800ms", "Throughput": "10", "Latency": "10ms"}, Endpoint: localhost:mi210/llama3.2-1b
* mi210/vit: {"Throughput(Samples/Second)": "10", "Latency": "10ms"}, localhost:mi210/vit
* turin/llama3.2-1b:  {"TTFT": "800ms", "Throughput": "10", "Latency": "10ms"}, localhost:mi210/llama3.2-1b
* turin/vit: {"Throughput(Samples/Second)": "10", "Latency": "10ms"}, localhost:mi210/vit

broker_address = "test.mosquitto.org" >>> demo_ui = localhost:demo (Subscriber)

**Replace localhost with actual IP**

```bash
sudo apt update
sudo apt install mosquitto mosquitto-clients
sudo ufw allow 1883 8501
```

`/etc/mosquitto/mosquitto.conf):`
```
bind_address 0.0.0.0
allow_anonymous true
```

https://hub.docker.com/_/eclipse-mosquitto


# Place your local configuration in /etc/mosquitto/conf.d/
#
# A full description of the configuration file is at
# /usr/share/doc/mosquitto/examples/mosquitto.conf.example

#pid_file /run/mosquitto/mosquitto.pid

persistence true
persistence_location /var/lib/mosquitto/

log_dest file /var/log/mosquitto/mosquitto.log

include_dir /etc/mosquitto/conf.d

bind_address 0.0.0.0
allow_anonymous true
listener 1883
########

$ docker run -d -p 1883:1883 eclipse-mosquitto

paho-mqtt==1.6.1

## Topics, Data: (Publishers) (Loadgen)
* mi210/llama3.2-1b: {"TTFT": "800ms", "Throughput": "10", "Latency": "10ms"}, Endpoint: localhost:mi210/llama3.2-1b
* mi210/vit: {"Throughput(Samples/Second)": "10", "Latency": "10ms"}, localhost:mi210/vit
* turin/llama3.2-1b:  {"TTFT": "800ms", "Throughput": "10", "Latency": "10ms"}, localhost:mi210/llama3.2-1b
* turin/vit: {"Throughput(Samples/Second)": "10", "Latency": "10ms"}, localhost:mi210/vit

broker_address = "test.mosquitto.org" >>> demo_ui = localhost:demo (Subscriber)




Replace localhost with actual IP.


sudo apt update
sudo apt install mosquitto mosquitto-clients

sudo ufw allow 1883 8501


/etc/mosquitto/mosquitto.conf):
bind_address 0.0.0.0

https://hub.docker.com/_/eclipse-mosquitto

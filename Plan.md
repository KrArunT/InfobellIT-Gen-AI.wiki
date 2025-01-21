Draw a mermaid diagram for:  

Deployment: 
Start.sh
 1. Deployment Script.sh
 2. Run Workload Gen.sh
 3. Demo.sh
    a) Llama2-UI
       Chat-UI
       Metrics:
         1. Latency
         2. Throughput
         3. TTFT
    b) ViT-UI
     Classification-UI
       Metrics:
         1. Latency
         2. Throughput(Samples/Second)
    c) EW-UI

[Node Admin] (CPU only)(Load Generator/Deployment Scripts ) (Main Entry-point)
[Node4] (CPU only)(Demo) (UI App) (3 APIs)
* [Node1] 
  - (CPU) (Llama3.2:1b)(ViT)(EW Running on CPU only) (3 Endpoints) (Docker-Compose with HA-Proxy)
* [Node2] (CPU+GPU) (Llama3.2:1b)(ViT)(EW Running on CPU only) (AI Workload offloaded to Accelerator) (3 Endpoints) (Docker-Compose with HA-Proxy)
* [Node3] (CPU+FPGA) (Llama3.2:1b)(ViT)(EW Running on CPU only) (AI Workload offloaded to Accelerator) (3 Endpoints) (Docker-Compose with HA-Proxy)
* 

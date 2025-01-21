# Distributed Deployment and Benchmarking
## Refine and draw a mermaid diagram for following architecture detail:  
Entry-point: 
Start.sh (Admin Node-1) (CPU only) (Ansible)
 - NodeList: ["Node-1"..."Node-5"]
 - Setup password-less access to each node
 
 1. Deployment Script.sh [(Scale Replica) to increase Expected (Throughput/Latency/Any Other Metric)]
    Node-1 (CPU only)
    - Deploy Llama3.2:1b --> API Endpoint
    - Deploy ViT --> API Endpoint
    - Deploy EW --> API Endpoint

    Node-2 (CPU+GPU)
    - Deploy Llama3.2:1b --> API Endpoint
    - Deploy ViT --> API Endpoint
    - Deploy EW --> API Endpoint 

    Node-3 (CPU+FPGA)
    - Deploy Llama3.2:1b --> API Endpoint
    - Deploy ViT --> API Endpoint
    - Deploy EW --> API Endpoint 

 2. Run Workload Gen.sh
    Node-4 (CPU only)
    - Start EchoSwift  --> Llama3.2:1b Endpoint
      * (Run benchmark and discover optimal user count for given SUT, scale number of replicas for expected QPS/Throughput)
    - Start ViT LoadGen --> ViT Enpdoint
    - Start EW --> EW Endpoint
    
 3. Demo.sh (Node-1)
    a) Llama2-UI
       Chat-UI
       Metrics:
         1. Latency
         2. Throughput
         3. TTFT

    b) VIT-UI
     Classification-UI
       Metrics:
         1. Latency
         2. Throughput(Samples/Second)

    c) EW-UI (TBD)
    d) Run benchmark and discover optimal user count/concurrent requests/parallel request, number of replicas required for given SUT, scale number of replicas for expected QPS/Throughput)


* [Node-1 Admin] (Deployment Scripts/Load Generator Scripts/Demo Scripts)(Main Entry-point)
* [Node-2](Llama3.2:1b)(ViT)(EW Running on CPU only) (3 Endpoints) (Docker-Compose with HA-Proxy)
* [Node-3](Llama3.2:1b)(ViT)(EW Running on CPU only) (AI Workload offloaded to Accelerator) (3 Endpoints) (Docker-Compose with HA-Proxy)
* [Node-4] (Llama3.2:1b)(ViT)(EW Running on CPU only) (AI Workload offloaded to Accelerator) (3 Endpoints) (Docker-Compose with HA-Proxy)
* [Node-5] (CPU only)(Demo) (UI App) (3 APIs)

## Misc. Info
- Ansible Playbook

graph TB
    A[Start.sh (Admin Node-1) (CPU only) (Ansible)]
    A1[NodeList: ["Node-1"..."Node-5"]]
    A2[Setup password-less access to each node]
    
    A --> A1
    A --> A2

    B[Deployment Script.sh (Scale Replica)]
    B1[Node-1 (CPU only)]
    B2[Deploy Llama3.2:1b --> API Endpoint]
    B3[Deploy ViT --> API Endpoint]
    B4[Deploy EW --> API Endpoint]

    B5[Node-2 (CPU+GPU)]
    B6[Deploy Llama3.2:1b --> API Endpoint]
    B7[Deploy ViT --> API Endpoint]
    B8[Deploy EW --> API Endpoint]

    B9[Node-3 (CPU+FPGA)]
    B10[Deploy Llama3.2:1b --> API Endpoint]
    B11[Deploy ViT --> API Endpoint]
    B12[Deploy EW --> API Endpoint]

    B --> B1 --> B2
    B --> B3
    B --> B4
    B --> B5 --> B6
    B --> B7
    B --> B8
    B --> B9 --> B10
    B --> B11
    B --> B12

    C[Run Workload Gen.sh]
    C1[Node-4 (CPU only)]
    C2[Start EchoSwift --> Llama3.2:1b Endpoint]
    C3[Run benchmark and discover optimal user count]
    C4[Start ViT LoadGen --> ViT Endpoint]
    C5[Start EW --> EW Endpoint]
    
    C --> C1 --> C2
    C --> C3
    C --> C4
    C --> C5

    D[Demo.sh (Node-1)]
    D1[Llama2-UI]
    D2[Chat-UI]
    D3[Metrics: Latency, Throughput, TTFT]
    
    D4[VIT-UI]
    D5[Classification-UI]
    D6[Metrics: Latency, Throughput(Samples/Second)]

    D7[EW-UI (TBD)]
    D8[Run benchmark and discover optimal user count]
    D9[Scale number of replicas for expected QPS/Throughput]
    
    D --> D1 --> D2
    D --> D3
    D --> D4 --> D5
    D --> D6
    D --> D7
    D --> D8
    D --> D9

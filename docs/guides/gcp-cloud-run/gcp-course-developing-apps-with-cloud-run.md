# **Developing Applications with Cloud Run on Google Cloud**

Cloud Run provides a **fully-managed compute** to **run containers**, simplifying running containerised workloads and abstracting away infrastructure management.

## **Learning Objectives**

- Understand the **fundamentals of Cloud Run**, including the **resource model**, **container lifecycle** and **autoscaling**
- **Develop** and **test applications locally** before deploying to Cloud Run
- Use **Service Identity** and **IAM** (Identity and Access Management) with Cloud Run
- **Integrate** Cloud Run applications with Google Cloud Services


## **1. Fundamentals of Cloud Run**

### **1.1 What is Cloud Run?**

- Cloud Run is a **fully managed compute platform** that lets you **deploy** and **run containers** directly on top of Google's infrastructure
- If you can build a container image of your application code written in any language, you can deploy the application on Cloud Run
- Cloud Run works well with other Google Cloud services

```mermaid
flowchart LR
    C["📦<br/><b>CONTAINER</b>"] -->|Deploy & Scale| CR(("🚀<br/><b>CLOUD RUN</b>"))
    CR --> H["🖥️<br/><b>HTTPS</b><br/>https://"]

    style C fill:#ffffff,stroke:#333,stroke-width:1.5px,color:#111
    style CR fill:#e8f0fe,stroke:#f9ab00,stroke-width:2.5px,color:#111
    style H fill:#ffffff,stroke:#333,stroke-width:1.5px,color:#111
```

***What is Cloud Run?** A fully managed compute environment to deploy and scale containerized apps.*

### **1.2 Services and Jobs**

On Cloud Run, your code can either run continuously as a service or as a job. Both services and jobs run in the same environment and can use the same integrations with other services on GCP.

- **Cloud Run services** are used to run code that responds to **web requests** or **events**
- **Cloud Run jobs** are used to run code that **performs a work (job)** and **quits** when the work is done

### **1.3 Cloud Run supports HTTPS**

A Cloud Run service provides you with the infrastructure required to run a reliable **HTTPS endpoint**. Your responsibility is to make sure your code listens on a **TCP (Transmission Control Protocol) port** and handles **HTTP requests**.

Cloud Run supports **secure HTTPS requests** to your application and:

- Provisions a valid **TLS (Transport Layer Security) certificate** and an **HTTPS endpoint** to support HTTPS requests. The endpoint is on a unique subdomain of the `*.run.app` domain. If necessary, you can configure a custom domain for your service.
- **Handles incoming requests**, decrypts and forwards them to your application.
    - The **Cloud Run Proxy** is the **managed front-end reverse proxy** (powered by Google Front End / Envoy) that sits in front of your container instances and handles all incoming network traffic before it ever reaches your application code.
- Supports **WebSockets**, **HTTP/2** and **gRPC**:
    * **HTTP/2:** Upgrades standard HTTP by multiplexing multiple concurrent requests over a single TCP connection with header compression—ideal for high-throughput REST APIs.
    * **WebSockets:** Establishes a persistent, two-way (full-duplex) connection where both client and server can push messages in real time—useful for live dashboards and streaming telemetry.
    * **gRPC:** A high-performance framework built on HTTP/2 that uses binary **Protocol Buffers** instead of JSON—best for fast, low-latency communication between internal services.

```mermaid
flowchart LR
    Client(("👥<br/><b>Client</b>"))
    URLs["https://*.run.app<br/>https://your.domain"]

    subgraph Service["<b>Cloud Run service</b>"]
        direction LR
        Proxy["<b>Cloud Run Proxy</b>"] -->|HTTP| Container["<b>Container instance</b>"]
    end

    Client -->|"HTTPS<br/><i>Web requests and events</i>"| Proxy
    URLs -.-> Proxy

    style Client fill:#1e8e3e,stroke:#137333,stroke-width:2px,color:#ffffff
    style URLs fill:none,stroke:none,color:#137333
    style Service fill:#f1f3f4,stroke:#dadce0,stroke-width:1.5px,color:#111111
    style Proxy fill:#1a73e8,stroke:#1557b0,stroke-width:1.5px,color:#ffffff
    style Container fill:#1a73e8,stroke:#1557b0,stroke-width:1.5px,color:#ffffff
    linkStyle 2 stroke:#f29900,stroke-width:2px,stroke-dasharray: 5 5
```

***Cloud Run supports HTTPS:** Incoming HTTPS requests (`*.run.app` or custom domain) terminate TLS at the Cloud Run Proxy and forward over HTTP to the container instance.*

### **1.4 Cloud Run jobs**

- If your **code performs work and then stops** (e.g. a script), you can use Cloud Run to run your code as a **job**.
- You can execute a job from the **command line using gcloud CLI**, [**schedule a recurring job**](https://docs.cloud.google.com/run/docs/execute/jobs-on-schedule?hl=en) or run it as a [**part of a workflow**](https://docs.cloud.google.com/workflows/docs/tutorials/run/cloud-run?hl=en).
- A job can start a **single container instance** or **multiple container instances** to run your application code or or job script **in parallel** (completing the job faster). Jobs that run multiple identical container instances are known as **Array jobs**.
    - For example, you can use an Array job to process multiple image files from Cloud Storage at the same time with multiple container instances.

### **1.5 Running Containers**

- For your service or job to be deployable to Cloud Run, you must package it in a **container image**
- Running containers ia a major advantage of Cloud Run. You can develop your applications in **any programming language** and run them on Cloud Run, as long as they can be **compiled** to a **64-bit Linux binary** and packaged in a container image

```mermaid
flowchart LR
    subgraph Stack["<b>Compiled for Linux 64-bit</b>"]
        direction TB
        B1(["Binaries"])
        B2(["Source code"])
        B3(["System packages"])
        B4(["Library dependencies"])
        B5(["Runtime"])
    end

    Stack -->|Packaged into| Image["📦<br/><b>Container image</b>"]

    style Stack fill:#f1f3f4,stroke:#dadce0,stroke-width:1.5px,color:#111111
    style B1 fill:#1a73e8,stroke:#1557b0,color:#ffffff
    style B2 fill:#1a73e8,stroke:#1557b0,color:#ffffff
    style B3 fill:#1a73e8,stroke:#1557b0,color:#ffffff
    style B4 fill:#1a73e8,stroke:#1557b0,color:#ffffff
    style B5 fill:#1a73e8,stroke:#1557b0,color:#ffffff
    style Image fill:#fbbc04,stroke:#f29900,stroke-width:2px,color:#111111
```

***Running containers:** Application code, dependencies, and runtime compiled for Linux 64-bit are packaged together into a single container image.*


### **1.5 Cloud Run features and benefits**

#### **Features**:

- **Unique HTTPS endpoint for each service**: every Cloud Run service is provided with an HTTPS endpoint on a unique subdomain of the `*.run.app` domain. You can configure custom domains as well.
- **Fast request-based autoscaling**: Cloud Run is built to rapidly scale out to handle all incoming requests. A service can rapidly scale up to 1000 container instances. If demand decreases, Cloud Run removes idle containers.
- **Built-in traffic management**: every deployment creates a new immutable revision. You can route incoming traffic to the latest revision or roll back to a previous revision. To perform a gradual rollout, you can also split traffic between multiple revisions at the same time
- **Private and public services**: a Cloud Run service can be reachable from the internet or you can restrict access.
- **Access resources in the VPC network**: Cloud Run container instances can reach resources in the Virtual Private Cloud (VPC) network through the [Serverless VPC Access Connector](https://docs.cloud.google.com/run/docs/configuring/connecting-vpc?hl=en).

#### **Benefits**:

- **Integrates with GCP services**: Cloud Run integrates with the broader ecosystem of GCP, which enables you to build full-featured applications. You can use:
    - Data storage services (Cloud SQL, GCS, Firestore, etc)
    - Cloud Logging for log ingestion and error reporting
    - IAM for service identification and authentication
- **Serverless**: Cloud Run is serverless, so you don't have to worry about infrastructure provisioning and management
- **Supports continuous delivery of code**: Cloud Run supports Continuous Integration and Delivery with source code repositories such as GitHub, BitBucket or Google Cloud Source Repositories.
- **Pay-per-use pricing for services**


### **1.6 Invoking Cloud Run**

A Cloud Run Service can be invoked in the following ways:

- **Send HTTPS requests to trigger a Cloud Run service**: you can send HTTPS requests to trigger a Cloud Run service at a stabkle HTTPS URL. Some use cases include:
    - Custom RESTful web API
    - Private microservice
    - HTTP middleware or reverse proxy for your web applications
    - Prepackaged web application
- **Use gRPC to connect Cloud Run services with other services**: for example, you can use gRPC to provide simple, high-performance communication between internal microservices. **gRPC** is a **high-performance communication framework** built on HTTP/2 that l**ets one service call functions on another service directly** using compact binary Protocol Buffers instead of slower JSON over REST. gRPC is a good option when you:
    - want to communicate between internal microservices
    - support high data loads (gRPC uses protocol buffers which are up to 7 times faster than REST calls)
    - need only a simple service definition and you don't want to write a full client library
    - use streaming gRPCs in your gRPC server to build more responsive applications and APIs
- **With WebSockets**: WebSockets applications are supported on Cloud Run with no additional configuration required
    - A **WebSocket** is a **communication protocol** that keeps a **single, persistent connection open between a client and a server** so **both can send data to each other in real time** without repeatedly opening new HTTP requests.
- **Push messages from PubSub**: you can use Pub/Sub to **push messages to the endpoint of your Cloud Run service**, where the **messages are then delivered to containers as HTTP requests**. Possible use cases:
    - Transforming data after receiving an event upon a file upload to a GCS bucket
    - Processing you GCP operations suite logs with Cloud Run by exporting them to Pub/Sub
    - Publishing and processing your own custom events from your Cloud Run services
- **Use Cloud Scheduler to run a Cloud Run service on a schedule**: you can use Cloud Scheduler to securely trigger a Cloud Run service on a schedule. This is similar to using cron jobs. Use cases include:
    - Performing backups regularly
    - Performing recurrent administration tasks, such as regenerating a sitemap or deleting old data, content, configurations, synchornisations or revisions
    - Generating bills or other documents
- **Use Cloud Tasks for executing asynchronous tasks**: you can securely [schedule a task](https://docs.cloud.google.com/run/docs/triggering/using-tasks?hl=en) to be asynchronously processed by a Cloud Run service.
- **Trigger a Cloud Run services with events from Eventarc**: you can use [**Eventarc**](https://cloud.google.com/blog/products/serverless/build-event-driven-applications-in-cloud-run) to trigger Cloud Run events from various Google Cloud sources. For example you can:
    - Use a GCS event (through Cloud Audit Logs) to trigger a data processing pipeline
    - Use a BigQuery event (through Cloud Audit Logs) to initiate downstream processing in Cloud Run each time a job is completed.

```mermaid
flowchart LR
    U1(["• Pre-packaged web app<br/>• 3rd party services<br/>• Private microservices<br/>• Middleware"])
    U2(["• Connect internal microservices<br/>• High loads of data (Faster than REST)"])
    U3(["Other Google Cloud services"])
    U4(["• Backup<br/>• Recurrent admin tasks (sync data)<br/>• Generating docs (bills)"])
    U5(["• Events from Google Cloud & 3rd party<br/>• Events in CloudEvents format"])
    U6(["📱 Mobile Apps"])

    T1["☁️ <b>Webhook</b> (https://)"]
    T2["⚡ <b>gRPC</b>"]
    T3["📨 <b>Pub/Sub</b>"]
    T4["⏰ <b>Cloud Scheduler</b>"]
    T5["🔄 <b>Eventarc</b>"]
    T6["🔥 <b>Firebase</b>"]

    CR(("🚀<br/><b>CLOUD RUN</b>"))

    U1 --> T1
    U2 --> T2
    U3 --> T3
    U4 --> T4
    U5 --> T5
    U6 --> T6

    T1 -.-> CR
    T2 -.-> CR
    T3 -.-> CR
    T4 -.-> CR
    T5 -.->|Events| CR
    T6 -.-> CR

    style CR fill:#e8f0fe,stroke:#1e8e3e,stroke-width:3px,color:#111111
    style T1 fill:#ffffff,stroke:#1a73e8,stroke-width:1.5px,color:#111111
    style T2 fill:#ffffff,stroke:#1a73e8,stroke-width:1.5px,color:#111111
    style T3 fill:#ffffff,stroke:#1a73e8,stroke-width:1.5px,color:#111111
    style T4 fill:#ffffff,stroke:#1a73e8,stroke-width:1.5px,color:#111111
    style T5 fill:#ffffff,stroke:#1a73e8,stroke-width:1.5px,color:#111111
    style T6 fill:#ffffff,stroke:#f29900,stroke-width:1.5px,color:#111111
    style U1 fill:#f1f8e9,stroke:#34a853,stroke-width:1.5px,color:#111111
    style U2 fill:#f1f8e9,stroke:#34a853,stroke-width:1.5px,color:#111111
    style U3 fill:#f1f8e9,stroke:#34a853,stroke-width:1.5px,color:#111111
    style U4 fill:#f1f8e9,stroke:#34a853,stroke-width:1.5px,color:#111111
    style U5 fill:#f1f8e9,stroke:#34a853,stroke-width:1.5px,color:#111111
    style U6 fill:#f1f8e9,stroke:#34a853,stroke-width:1.5px,color:#111111
```

***How does Cloud Run work? (Invoke / Triggers):** Cloud Run services can be invoked synchronously via HTTPS Webhooks, gRPC, or Firebase Hosting, or triggered asynchronously via Pub/Sub, Cloud Scheduler, and Eventarc.*


### Summary

- Cloud Run is a managed serverless product on GCP that runs and autoscales containers on-demand
- You can deploy any containerised application that handles web requests
- Cloud Run handles HTTPS requests to your application

---

## **2. Resource Model**

### **2.1 Cloud Run services**

- The **service** is the **main resource of Cloud Run**. Each service is located in a **specific GCP region** where Cloud Run is available
- Services are a **regional resource** and **container instances** of a service can start in **any zone in the region**. For redundancy, services with high traffic and many container instances are spread out over multiple zones in the region. This means that if Cloud Run is experiencing issues in one zone, your service will continue to serve requests.
- A given GCP project can run many services in different regions
- Each service exposes a unique endpoint and automatically scales the underlying infrastructure to handle incoming requests. 

```mermaid
flowchart LR
    ReqA[ ] -->|Requests| ServiceA[Service A]
    ServiceB[Service B] <---|Requests| ReqB[ ]

    subgraph Project [Google Cloud Project]
        direction LR
        subgraph Region1 [Region 1]
            ServiceA
        end
        subgraph Region2 [Region 2]
            ServiceB
        end
    end

    %% Styling to match the diagram
    classDef invisible fill:none,stroke:none,width:0px,height:0px;
    classDef project fill:#2b7de9,stroke:#1a5bb8,color:#ffffff,font-weight:bold;
    classDef region fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef service fill:#1e8e3e,stroke:#137333,color:#ffffff,font-weight:bold;

    class ReqA,ReqB invisible;
    class Project project;
    class Region1,Region2 region;
    class ServiceA,ServiceB service;
```

***Cloud Run services**: Cloud Run services are regional resources deployed within a Google Cloud Project, receiving incoming requests independently in their respective regions (such as Region 1 and Region 2).*


### **2.2 Cloud Run revisions**

- Each deployment of your application container image to Cloud Run creates a revision. A **revision** consists of a **specific container image**, along with the **environment settings**, such as environment variables, memory limits or concurrency value. 
- Revisions are **immutable**. Once a revision has been created, it cannot be modified. For example, when you deploy a container image to a new Cloud Run service, the first revision is created. If you modify your application code and deploy a different container image to that same service, a second revision is created.
- Requests to your application are automatically routed as soon as possible to the latest healthy service revision.
- Each service revision that receives requests is **automatically scaled** with the **number of container instances needed** to handle all these requests. 
- A **container instance** can receive **many requests at the same time**. With the **concurrency setting**, you can **set the maximum number of requests** that can be sent **in parallel** to a given container instance.

```mermaid
flowchart LR
    ReqA[ ] -->|Requests| ServiceA
    ServiceB <---|Requests| ReqB[ ]

    subgraph Project [Google Cloud Project]
        direction LR
        subgraph Region1 [Region 1]
            subgraph ServiceA [Service A]
                direction LR
                RevA2[Revision A2] --> ContA[Container Instances<br/>3x]
                RevA1[Revision A1]
            end
        end
        subgraph Region2 [Region 2]
            subgraph ServiceB [Service B]
                direction RL
                RevB2[Revision B2] --> ContB[Container Instances<br/>2x]
                RevB1[Revision B1]
            end
        end
    end

    %% Styling to match the diagram
    classDef invisible fill:none,stroke:none,width:0px,height:0px;
    classDef project fill:#2b7de9,stroke:#1a5bb8,color:#ffffff,font-weight:bold;
    classDef region fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef service fill:#1e8e3e,stroke:#137333,color:#ffffff,font-weight:bold;
    classDef revision fill:#d2e3fc,stroke:#1a73e8,color:#202124;
    classDef container fill:#fbbc04,stroke:#e37400,color:#202124,font-weight:bold;

    class ReqA,ReqB invisible;
    class Project project;
    class Region1,Region2 region;
    class ServiceA,ServiceB service;
    class RevA1,RevA2,RevB1,RevB2 revision;
    class ContA,ContB container;
```

***Cloud Run revisions**: Each Cloud Run service consists of immutable revisions (such as Revision A1/A2 and B1/B2). Incoming requests are routed to the active revision (e.g., Revision A2 and B2), which automatically scales out into multiple container instances to handle the workload.*

### **2.3 Cloud Run jobs**

- Each job is located in a specific GCP region
- A **job** consists of **one or multiple independent tasks** that are **executed in parallel** in a given job execution. Each tasks runs one container instance
- When a job is executed, a job execution is created in which all job tasks are started. All tasks in a job execution must complete successfully for the job execution to be successfull
- To **handle task failures**, you can set **timeouts** and **specify the number of retries**

### **2.4 Regions and zones**

- **Cloud Run** is a **regional service** that lets you choose a region where your containers are deployed. 
- A **region** is a **geographic location** where **cloud resources** are **hosted**.
- A **region** has **3 or more zones**. A **zone** is a **deployment area** for cloud resources within a region. Zones are considered as single failure domains within a region.
- Both zones and regions are logical abstractions of underlying physical resources that are provided in one or more data centres.
- For **high availability**, Cloud Run **distributes your containers over multiple zones in a region**, making your application resislient against the failure of a zone.

```mermaid
flowchart LR
    User((User)) -->|Requests| Revision

    subgraph Region [Region]
        direction LR
        Revision[Service revision]

        subgraph ZoneA [Zone A]
            ContA[Container]
        end
        subgraph ZoneB [Zone B]
            ContB[Container]
        end
        subgraph ZoneC [Zone C]
            ContC[Container]
        end

        Revision --> ContA
        Revision --> ContB
        Revision --> ContC
    end

    %% Styling to match the diagram
    classDef user fill:#9aa0a6,stroke:#5f6368,color:#ffffff,font-weight:bold;
    classDef region fill:#e8f0fe,stroke:#aecbfa,color:#202124,font-weight:bold;
    classDef zone fill:#ffffff,stroke:#dadce0,color:#202124;
    classDef revision fill:#dadce0,stroke:#9aa0a6,color:#202124;
    classDef container fill:#fbbc04,stroke:#e37400,color:#202124,font-weight:bold;

    class User user;
    class Region region;
    class ZoneA,ZoneB,ZoneC zone;
    class Revision revision;
    class ContA,ContB,ContC container;
```

* **Cloud Run regions and zones**: Cloud Run is a regional resource that automatically spreads a service revision's container instances across multiple zones (such as Zone A, Zone B, and Zone C) within a region for redundancy and high availability.*

### Summary

- The **main resource** in **Cloud Run** is a **service**
- A **service** consists of **one or more revisions**. Service **revisions** are **immutable**
- A **service revision** consists of a **specific container image** and **configurations** such as environment variables or concurrency value
- A **container instance** handles **requests** to a service revision
- On Cloud Run you can also run your code as a **job** that **performs work** and **quits** when done

___

## **3. Container lifecycle**

### **3.1 Creating a Cloud Run service**

- When you **deploy a container image** for the first time to Cloud Run, a **service** and its **first revision** is created.
- You can **deploy a container image** from the **Google Cloud console**, the **gcloud CLI** or from a **YAML configuration file**
- Each **service** has a **unique** and **permanent HTTPS endpoint URL** that does not change over time
- In Cloud Run, you interact primarily with a service resource to perform tasks such as deploying a new container image, rolling back to a previous deployed revision and changing configuration settings such as environment variables and scaling 

### **3.2 Handling requests to a service**

- The **service HTTPS endpoint** is on a **subdomain** of the **`*.run.app` domain**
- To **handle requests** that are sent to the service endpoint URL, **Cloud Run starts a container** and forwards the requests to the container

### **3.3 Container lifecycle**

[https://cloud.google.com/blog/topics/developers-practitioners/lifecycle-container-cloud-run](https://cloud.google.com/blog/topics/developers-practitioners/lifecycle-container-cloud-run)

The **relevant states** of a **container** are:

- **Starting**: the starting state is when Cloud Run materialises the container image and starts your application
- **Serving requests**: This is when your container is handling web requests
- **Idle**: the container is idle when is not handling web requests
- **Shutting down**: if you handle the shutdown hook, Cloud Run lets you stop your application gracefully
- **Stopped**: the final state in the lifecycle is when the container is stopped


```mermaid
flowchart LR
    subgraph Lifecycle [🔄 Container instance lifecycle]
        direction LR

        Starting["<b>🚀 Starting</b><br/>Container<br/>(Initialising)"]
        Serving["<b>⚡ Serving requests</b><br/>Container<br/>(Active CPU)"]
        Idle["<b>💤 Idle</b><br/>Container<br/>(Throttled CPU)"]
        ShuttingDown["<b>🛑 Shutting down</b><br/>Container<br/>(Terminating)"]
        Stopped["<b>⬛ Stopped</b><br/>(Instance removed)"]

        Starting --> Serving
        Serving -.-> Idle
        Idle -.-> ShuttingDown
        ShuttingDown -.-> Stopped
    end

    %% Updated distinct color palette for each state
    classDef frame fill:#f8fafc,stroke:#cbd5e1,color:#334155,font-weight:bold;
    classDef starting fill:#fff7ed,stroke:#f97316,stroke-width:2px,color:#c2410c;
    classDef serving fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#047857;
    classDef idle fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#1d4ed8;
    classDef shuttingdown fill:#fef2f2,stroke:#ef4444,stroke-width:2px,stroke-dasharray:5 5,color:#b91c1c;
    classDef stopped fill:#f3f4f6,stroke:#6b7280,stroke-width:2px,stroke-dasharray:2 4,color:#374151;

    class Lifecycle frame;
    class Starting starting;
    class Serving serving;
    class Idle idle;
    class ShuttingDown shuttingdown;
    class Stopped stopped;
```

***Container instance lifecycle**: A container instance starts up (initialising), transitions to serving requests with active CPU, enters an idle state with reduced/throttled CPU when no requests are active, and eventually shuts down and stops as resources are reclaimed.*

### **Container lifecycle: Starting --> Serving requests**

The Starting phase begins when Cloud Run pulls a container image and ends when the container starts to serve requests. Starting a container requires 4 steps:

1. **Downloads and materialises the container image**: Cloud Run creates the container's root file system by materialising the container image
2. **Runs your application**: once the container file system is ready, Cloud Run runs the entrypoint program of the container (your application)
3. **Waits for your application to accept TCP connections**: while your application is starting, **Cloud Run continuously probe port 8080** to **check whether your application is ready** (you can change the port number if you need to):

    - You can configure HTTP, TCP and gRPC startup health check and liveness probes for new and existing Cloud Run services using a YAML file
    - A startup probe can be used to determine when a container has started and is ready to accept traffic. For more information on setting up these types of probes check this documentation: [https://docs.cloud.google.com/run/docs/configuring/healthchecks](https://docs.cloud.google.com/run/docs/configuring/healthchecks?hl=en)

    - **TCP** (**Transmission Control Protocol**) is a **reliable two way communication link** established **between 2 devices** (e.g. a browser and a server) **over a network before they exchange data**. It ensures that **data** is **broken into packets**, **delivered in the right order** and **without missing pieces**. 

4. **Forward requests**: once your application starts accepting TCP connections, **Cloud Run forwards incoming web requests to your container**. This ensures that your application only opens the port when it is ready to handle requests.

Cloud Run pulls container image from internal storage. However, there are two distinct events when Cloud Run pulls a container image and two different sources Cloud Run can pull from:

- When you **deploy a container image for the first time**, Cloud Run pulls and copies it from **Artifact Registry** and then stores it in its internal storage
- When **Cloud Run starts a new container**, it pulls the container image from its **internal storage**. The internal storage is optimised to make sure that large container images load as fast as tiny ones. 
    - Because Cloud Run copies the container images it also insulates your service from failures in Artifact Registry or when you accidentally remove a deployed container image from Artifact registry


```mermaid
flowchart LR
    subgraph AR [Artifact Registry]
        ImgAR[Container image]
    end

    subgraph CloudRun [Cloud Run]
        direction LR
        subgraph Storage [Internal storage]
            ImgInternal[Container image]
        end
        subgraph Service [Service]
            Container[Container instance]
        end
        ImgInternal -->|Start| Container
    end

    ImgAR -->|Deploy| ImgInternal

    %% Styling to match the diagram
    classDef ar fill:#ffffff,stroke:#dadce0,color:#202124,font-weight:bold;
    classDef cloudrun fill:#ffffff,stroke:#dadce0,color:#202124,font-weight:bold;
    classDef subbox fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef image fill:#d2e3fc,stroke:#1a73e8,color:#202124;
    classDef container fill:#fbbc04,stroke:#e37400,color:#202124,font-weight:bold;

    class AR ar;
    class CloudRun cloudrun;
    class Storage,Service subbox;
    class ImgAR,ImgInternal image;
    class Container container;

    linkStyle 0,1 stroke:#1e8e3e,stroke-width:2px;
```

***Container image lifecycle in Cloud Run**: When you deploy a service, Cloud Run pulls and copies the container image from Artifact Registry into its own internal storage; later, whenever a new container instance starts, Cloud Run pulls the image directly from that internal storage.*

### **Container lifecycle: Serving requests --> Idle**

- A **container** is in the **serving requests state** as long as it **handles web requests**
- If a container handles **no requests for 100 ms**, the container transitions into the **idle** state
- An **idle** container does **not serve requests**
- An **idle** container does **not incur charges**: you are only billed for the resources your container uses when it is starting, handling requests or shutting down
- Cloud Run **throttles the CPU of an idle container to nearly zero**, which means the application will run very slowly. You can change this behaviour so CPU is always allocated and available even when there are no incoming requests. Setting the CPU to be always allocated can be useful for running short-lived background tasks and other asynchronous processing tasks. If you choose the CPU always allocated setting, you are charged for the entire lifecycle of the container instance ([https://docs.cloud.google.com/run/docs/configuring/billing-settings?hl=en](https://docs.cloud.google.com/run/docs/configuring/billing-settings?hl=en))
- When your container's CPU is throttled, you can't reliably perform background tasks on your container. [To **schedule tasks** on **Cloud Run** you can use **Cloud Tasks**](https://docs.cloud.google.com/run/docs/triggering/using-tasks?hl=en)
- Network requests to third parties are likely to fail while the container is idle
- An idle container can be shut down at any time. You do, however, have a lifecycle hook you can use to shut down gracefully

### **Container lifecycle: Idle --> Serving requests**

- Containers can go from idle to serving requests and back again many times.
- When a container handles a request after being idle, the container goes from the idle
state to serving requests. During this state transition, Cloud Run will unthrottle the
container’s CPU, and return full access to the container immediately. Your application,
and users won’t notice any lag.
- To handle traffic spikes and minimize cold starts, Cloud Run may keep some
instances idle for a maximum of 15 minutes.
- The **minimum instances setting** ensures that Cloud Run always keeps a certain
number of container instances ready to serve requests

### **Container lifecycle: Shutting down**

- If your container is **idle**, Cloud Run can decide to **stop it**. By default, a **container** just **disappears** when it’s **shut down**.
- However, you can build your application to handle a **SIGTERM signal**. The SIGTERM signal warns your application that shutdown is imminent. That gives the application **10 seconds to clean up** things before the container is removed, such as closing database connections or flushing buffers with data.
- You can [learn how to handle SIGTERMs on Cloud Run so that you can **gracefully shut down** your application](https://cloud.google.com/blog/topics/developers-practitioners/graceful-shutdowns-cloud-run-deep-dive)

- **Stopping gracefully** allows your application time to clean up. Examples of things your application can do are:
    - **Close open TCP connections, file descriptors, and database connections**. Most downstream systems are slow to time out idling connections, If your application experiences much scaling up and down, you might hit maximum connection errors if you don’t close connections.
    - **Flush** any **buffers** that you have with **data**, such as telemetry data, or any other data that you batch before sending.
    - Finally, it’s **useful to write a log that’ll help with debugging later**. Most programming languages provide libraries to trap termination signals like SIGTERM and run routines before your application terminates.

### **Container lifecycle: Stopped**

- If your application does not handle the SIGTERM signal, Cloud Run immediately stops the container. In this case, the process just stops and disappears. 
- Cloud Run never stops a container while it serves requests under normal circumstances. However, a container can **stop suddenly**:
    - If your **application exits** (for instance due to an **error** in your **application code**)
    - If the **container exceeds the memory limit**. By default, the memory allocated to each container instance of a revision or job is 512 MiB.
- If a container stops while it’s handling requests, all in-flight requests are terminated and fail with an error. While Cloud Run starts a replacement container, new requests might have to wait.
- To avoid running out of memory, you can **configure memory limits**. By default, a container is allocated 512 MiB of memory on Cloud Run, but you can increase the allocation to 32 GiB.

### Summary
- Cloud Run keeps a copy of your container image in its internal storage to start containers fast. This way, large container images load just as quickly as tiny container images.
- When your application listens on TCP connections, Cloud Run decides it is ready to handle web requests, and starts to forward them to the container.
- There’s no way to control when a container stops, but in order to shut down gracefully, your application should catch the SIGTERM signal. When it does, it gets 10 seconds to clean up.
- Finally, Cloud Run never stops a container that is handling requests, but application crashes and memory limits can stop a container that is serving requests.

---

## **4. Autoscaling with Cloud Run**

- To maintain the capacity to handle incoming requests to your service, **Cloud Run automatically increases the number of container instances** of a service revision when necessary. This feature is known as **autoscaling**.
- **Requests** to a **service revision** are **distributed** by an **internal Application Load Balancer** across the group of container instances:
    - If **all container instances** are **busy**, Cloud Run adds **additional instances**.
    - When **demand decreases**, Cloud Run **stops sending traffic** to some instances and **shuts them down**.
    - A container instance can receive many requests at the same time. With the **concurrency setting**, you can set the **maximum number of requests** that can be **sent in parallel** to a **given container instance**.

In addition to the rate of incoming requests to your service, the number of container instances is affected by:

- The CPU utilization of existing instances when they are processing requests (with a target of 60% of utilization).
- The maximum concurrency setting.
- The minimum and maximum number of container instances setting.
    - The number of container instances in a Cloud Run service is limited to 1,000 instances by default. If you need more, you can submit a request for a quota increase.

```mermaid
flowchart LR
    %% Incoming Users
    subgraph Users["Incoming Requests"]
        direction TB
        U1(("Users"))
        U2(("Users"))
        U3(("Users"))
    end

    %% Cloud Run Service Revision
    subgraph Service["Service Revision"]
        direction LR
        LB["Internal<br/>Application<br/>Load Balancer"]
        
        subgraph Containers["Container Instances"]
            direction TB
            C1["Container"]
            C2["Container"]
            C3["Container"]
            DOTS["[...]"]
            C4["Container"]
        end
    end

    %% Annotations
    Note1["Cloud Run handles<br/>all incoming requests,<br/>adding more containers<br/>to distribute the load."]
    Note2["Maximum 1,000"]

    %% Connections
    U1 & U2 & U3 --> LB
    LB --> C1
    LB --> C2
    
    %% Dashed Annotation Links
    C1 <-.- Note1
    C4 <-.- Note2

    %% Styling to match the image
    classDef userStyle fill:#34a853,stroke:#34a853,color:#ffffff;
    classDef lbStyle fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef activeContainer fill:#fbbc04,stroke:#e3a800,color:#000000;
    classDef inactiveContainer fill:#e0e0e0,stroke:#bdbdbd,color:#000000;
    classDef textOnly fill:none,stroke:none,color:#3c4043;
    classDef serviceBox fill:#f8f9fa,stroke:#dadce0,color:#000000;

    class U1,U2,U3 userStyle;
    class LB lbStyle;
    class C1,C2 activeContainer;
    class C3,C4 inactiveContainer;
    class DOTS,Note1,Note2 textOnly;
    class Service serviceBox;
```

*This diagram illustrates **how Cloud Run automatically scales a service revision** by routing incoming user requests through an **internal application load balance**r and dynamically adding up to 1,000 container instances to distribute the load.*


### **4.1 Scale to zero**

- If there are **no incoming requests** to your service, even the **last remaining container instance will be shut down**. This is commonly referred to as **scale to zero**.
- This feature is attractive for economic reasons because you don’t pay for container instances that are idling.
- A new container instance will start on demand when a new request is sent to your service.
- To **reduce the latency of your service** when there are no instances, you can configure Cloud Run to **keep a minimum number of container instances active**.

### **4.2 Request queuing**

- The **first few requests** that come in after your service scaled to zero will **queue** while the **first container instance starts**. This is known as a ‘**cold start**’.
- To reduce the latency of your service, you can configure Cloud Run to keep a minimum number of container instances idle.
- These instances will be ready to process requests when they are received.

### **4.3 Minimum instances**

- To **change the default ‘scale to zero’ behavior**, you **specify a minimum number of container instances to be kept warm** and ready to serve requests.
- With minimum instances set, Cloud Run keeps at least the number of minimum instances running, even if they're not serving requests (idle).
- As your service receives requests, the number of active instances might increase and the number of idle instances decrease.
- **Idle instances** that are **kept running using the minimum instances feature** incur **billing costs**.
- You can set or update the minimum instances configuration for your service in the Google Cloud console, using the gcloud CLI, a YAML configuration file, or Terraform.
- [Set minimum instances for services](https://docs.cloud.google.com/run/docs/configuring/min-instances?hl=en)

```bash
gcloud run services update my-service –-min-instances 3
```

### **4.4 Maximum instances**

- If you deploy a service that scales up to many container instances, you will incur costs for running those containers.
- If your Cloud Run service scales up to many container instances in a short time period, your downstream systems might not be able to handle the additional traffic load. You’ll need to understand the throughput capacity of those downstream systems when configuring your Cloud Run service.
- For example, your Cloud Run service might interact with a database that can only handle a certain number of concurrent open connections.
- To **limit the total number of container instances that can be started**, for **cost control reasons**, or for b**etter compatibility with other resources used by your service**, use the maximum container instances setting for your service revision. Be aware that setting maximum instances too low affects the ability of Cloud Run to scale up to serve all incoming requests.
- By **default**, Cloud Run services are configured to **scale out to a maximum of 100 instances**. You can set or update the maximum instances configuration for your service in the Google Cloud console, using the gcloud CLI, a YAML configuration file, or Terraform.

```bash
gcloud run services update my-service –-max-instances 3
```

### **4.5 Maximum concurrency**

- Each service revision is **automatically scaled to the number of container instances needed to handle all incoming requests**. When more container instances are processing requests, **more CPU and memory will be used**, resulting in higher costs.
- To give you more control, Cloud Run provides a **maximum concurrent requests per instance setting**, that specifies the **maximum number of requests that can be processed simultaneously** by a **given container instance**. 
- Cloud Run automatically adjusts the concurrency up to the configured maximum.
- By **default**, each Cloud Run container instance can receive **up to 80 requests at the same time**; you can increase this to a **maximum of 1000**.
- Consider setting the **maximum concurrency** to `1` if:
    - **Each request** uses **most** of the **available container CPU** or **memory**.
    - You application code is **not** designed to **handle multiple requests** at the same time.
    - Your application code relies on **global states** that **cannot be shared by multiple requests**.
- If your container cannot process many requests concurrently, you should consider lowering the maximum concurrency setting.
- The number of concurrent requests that each container instance can serve can be limited by the technology stack, and the use of shared resources such as variables and database connections. Setting a higher maximum concurrency could have an effect on downstream services when there are traffic spikes to your service.
- Also, as each request to your service requires some amount of additional memory, a high maximum concurrency setting could increase the overall memory requirement of your container.
- You can set or update the maximum concurrency configuration for your service in the Google Cloud console, using the gcloud CLI, a YAML configuration file, or Terraform.
- Configure your service with an optimal concurrency configuration to maintain stability under expected load. You can achieve this by **load testing your application with tools** that support **configurable concurrency configuration**.

```bash
gcloud run services update my-service –-concurrency 1
```


### Summary

- The **first few requests** that come in **after your service scaled to zero** will **queue** while the first container instance starts.
- To r**educe the latency of your service** when there are no instances, configure Cloud Run to **keep a minimum number of container instances active** with the **minimum instances setting**.
- For **cost control** reasons, or for **better compatibility with other resources** used by your service, use the **maximum container instances setting** to **limit the total number of container instances** that can be started.
- You can **control CPU**, **memory usage**, and **related costs** by setting the **concurrency configuration** to allow a container instance to process multiple requests at the same time.

___

## **5. Access control with IAM**

### **5.1 GCP uses APIs**

- One way to look at **Google Cloud** is that it’s a **collection of APIs** that lets you **create** and **manage virtual resources**, like virtual machines, Cloud Run services, load balancers, or a Pub/Sub topic and a database table on a Cloud SQL database server.
- To **manage** your **infrastructure**, you **interact** with these **APIs** with:
    - The **web console** from a **browser**.
    - The **gcloud CLI**.
    - **Terraform** (a **third party application** that lets you practice **infrastructure as code**).
    - **Client libraries** from your **application code**.
- The key thing to realize is that Google Cloud is a collection of APIs that let you create virtual resources


### **5.2 Deploying a container image is an API call**

- As an example, **deploying a container image** to **Cloud Run** is an **API call**.
- When you run the **`gcloud run deploy command`** on your local machine using the gcloud CLI, an **API call** is made to the **Cloud Run service** on `run.googleapis.com` to **deploy** the **container image**.

```mermaid
flowchart LR
    subgraph Local[" "]
        direction TB
        subgraph Flow[" "]
            direction LR
            You(("👤 You")):::user -- "Run program" --> CLI["gcloud CLI"]:::gcpBlue
        end
        Cmd["$: gcloud run deploy"]:::terminal
    end

    subgraph GCP["Google Cloud"]
        direction TB
        API["Cloud Run<br/>Management API"]:::gcpBlue
        Endpoint["[https://run.googleapis.com]"]:::url
    end

    CLI -- "API call" --> API

    classDef user fill:#f29900,stroke:#d98200,color:#fff,stroke-width:2px;
    classDef gcpBlue fill:#1a73e8,stroke:#1557b0,color:#fff,stroke-width:2px;
    classDef terminal fill:#dadce0,stroke:#bdc1c6,color:#202124,stroke-width:1px,font-family:monospace;
    classDef url fill:none,stroke:none,color:#3c4043,font-family:monospace;
    style Local fill:#f1f3f4,stroke:#e8eaed,color:#202124;
    style Flow fill:none,stroke:none;
    style GCP fill:#e8f0fe,stroke:#d2e3fc,color:#202124;
```

***Deploying with gcloud CLI**: Running `$: gcloud run deploy` executes the gcloud CLI, which sends an API call to the Cloud Run Management API (https://run.googleapis.com) on Google Cloud.*

### **5.3 IAM authorizes API calls**

- **Identity and Access Management** (**IAM**) is a **Google Cloud service** that lets you **create** and **manage permissions** for **Google Cloud resources**.
- IAM verifies the **identity of the caller**, and **checks** if it has **permissions** to perform the API call. If that check fails, it rejects the call.
- It’s important to note that IAM works the same way, regardless if you’re deploying a new revision of a Cloud Run application (API call), or if your application code publishes a message to Pub/Sub using Google Cloud APIs.
- In both examples, IAM performs the authorization of the API calls. 

```mermaid
flowchart LR
    subgraph Sources[" "]
        direction TB
        You(("👤 You")):::user
        subgraph CR["Cloud Run"]
            App["Your<br/>application"]:::app
        end
    end

    subgraph IAMBox["🛡️ IAM"]
        Gate["🚧 Access Gate"]:::gate
    end

    Auth["Performs authorization"]:::authText
    APIs["Google Cloud<br/>APIs"]:::gcpBlue

    You -- "API calls" --> IAMBox
    App -- "API calls" --> IAMBox
    IAMBox --> APIs
    IAMBox --> APIs
    Auth -.-> IAMBox

    classDef user fill:#f29900,stroke:#d98200,color:#fff,stroke-width:2px;
    classDef app fill:#e66c00,stroke:#b35400,color:#fff,stroke-width:2px;
    classDef gcpBlue fill:#1a73e8,stroke:#1557b0,color:#fff,stroke-width:2px;
    classDef gate fill:#dadce0,stroke:#9aa0a6,color:#202124,stroke-width:1px;
    classDef authText fill:none,stroke:none,color:#e66c00,font-weight:bold;
    style Sources fill:none,stroke:none;
    style CR fill:#f1f3f4,stroke:#e8eaed,color:#202124;
    style IAMBox fill:#e8eaed,stroke:#dadce0,color:#202124;
```

***IAM authorizes API calls**: API calls from both you and your application running on Cloud Run pass through IAM, which performs authorization before allowing access to Google Cloud APIs.*

### **5.4 IAM uses policies**

- To **check if you’re authorized** to **perform certain actions** on **Google Cloud resources**, IAM uses **policies**.
- For example, to publish a message to a Pub/Sub topic, IAM checks an IAM policy that is attached to the Pub/Sub topic.
- If that **policy** has a **binding** that allows you to publish the message, IAM lets the call through

```mermaid
flowchart LR
    %% Components
    IAM["IAM"]
    Policy["IAM Policy"]
    Attach(("📎"))
    Resource["Cloud resource<br/>(Pub/Sub topic)"]

    %% Connections
    IAM -->|"Checks authorization"| Policy
    Policy ---|"Attached to"| Attach
    Attach --> Resource

    %% Styling to match the image
    classDef iamBox fill:#e8eaed,stroke:#dadce0,color:#202124;
    classDef policyStyle fill:#4285f4,stroke:#1a73e8,color:#ffffff;
    classDef attachStyle fill:#188038,stroke:#188038,color:#ffffff;
    classDef resourceStyle fill:#1a73e8,stroke:#1557b0,color:#ffffff;

    class IAM iamBox;
    class Policy policyStyle;
    class Attach attachStyle;
    class Resource resourceStyle;
```

### **5.5 IAM policy**

- An **IAM Policy** is a **list of policy bindings**. A policy binding **binds a member (identity) to a single role**.
- In the example, if you have the role “`Pub/Sub Publisher`”, you’re allowed to send messages to the Pub/Sub topic that the IAM policy is attached to.
- A **member** can have **multiple policy bindings** in an **IAM policy** enabling that member to have **more than one role.**
- A **role** contains a **set of permissions** that allows the member identity to perform specific actions on Google Cloud resources. In the example, the Pub/Sub Publisher role includes the `pubsub.topics.publish` permission that provides access to publish messages to a topic.
- For more information on roles and permissions view the [Cloud IAM documentation](https://docs.cloud.google.com/iam/docs/roles-overview?hl=en).

```mermaid
flowchart LR
    %% Main Components
    Policy["IAM Policy"]

    subgraph Binding["Policy binding"]
        direction TB
        subgraph MemberBox["Member"]
            Member(("Member ID"))
        end
        subgraph RoleBox["Role"]
            Role["Pub/Sub Publisher"]
        end
    end

    subgraph PermBox["Permissions"]
        Perm["pubsub.topics.publish"]
    end

    %% Annotations
    Note1["A policy binding<br/>grants a role to a<br/>member."]
    Note2["A member can have<br/>more than one role<br/>with multiple policy<br/>bindings."]

    %% Connections
    Policy -->|"Contains<br/>policy bindings"| Binding
    Role --> Perm

    %% Dashed Annotation Links
    Binding -.-> Note1
    Binding -.-> Note2

    %% Styling to match the image
    classDef policyStyle fill:#4285f4,stroke:#1a73e8,color:#ffffff;
    classDef bindingBox fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef innerBox fill:#e8eaed,stroke:#dadce0,color:#202124;
    classDef memberStyle fill:#f29900,stroke:#e37400,color:#ffffff;
    classDef roleStyle fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef permStyle fill:#188038,stroke:#137333,color:#ffffff;
    classDef textOnly fill:none,stroke:none,color:#3c4043;

    class Policy policyStyle;
    class Binding bindingBox;
    class MemberBox,RoleBox,PermBox innerBox;
    class Member memberStyle;
    class Role roleStyle;
    class Perm permStyle;
    class Note1,Note2 textOnly;
```

### **5.6 IAM authorization**

Now, let’s bring everything together.

- An **IAM policy** is **always attached** to a **resource**. In this example, you’re authorized to publish messages to the topic because:

    1. You’re a member of a policy binding.
    2. The binding has the role Pub/Sub Publisher.
    3. The binding is part of an IAM Policy, which is attached to the topic.

- Another way to say this is that the policy binding in the IAM policy grants you the permission to publish messages to a specific topic. 

```mermaid
flowchart LR
    %% Identity
    Identity(("Identity"))

    %% Authorization Boundary
    subgraph Auth["Authorization"]
        direction LR
        subgraph Binding["Policy binding"]
            direction TB
            subgraph MemberBox["Member"]
                MemberID(["Member ID"])
            end
            subgraph RoleBox["Role"]
                Role["Pub/Sub Publisher"]
            end
        end

        Policy["IAM Policy"]
    end

    %% Attachment and Resource
    Attach(("📎"))
    Resource["Cloud resource<br/>(Pub/Sub Topic)"]

    %% Connections
    Identity -->|"Member of"| Binding
    Binding -->|"Part of"| Policy
    Policy ---|"Attached to"| Attach
    Attach --> Resource

    %% Dashed Authorization Override Link
    Identity -.->|"Authorized to publish messages on"| Resource

    %% Styling to match the image
    classDef identityStyle fill:#f29900,stroke:#e37400,color:#ffffff;
    classDef authBox fill:#ffffff,stroke:#dadce0,color:#202124;
    classDef bindingBox fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef innerBox fill:#e8eaed,stroke:#dadce0,color:#202124;
    classDef memberIdStyle fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef roleStyle fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef policyStyle fill:#4285f4,stroke:#1a73e8,color:#ffffff;
    classDef attachStyle fill:#188038,stroke:#188038,color:#ffffff;
    classDef resourceStyle fill:#1a73e8,stroke:#1557b0,color:#ffffff;

    class Identity identityStyle;
    class Auth authBox;
    class Binding bindingBox;
    class MemberBox,RoleBox innerBox;
    class MemberID memberIdStyle;
    class Role roleStyle;
    class Policy policyStyle;
    class Attach attachStyle;
    class Resource resourceStyle;
```

### **5.7 Making a Cloud Run service public**

- As previously mentioned, **IAM** is about **managing access to Google APIs** to **create** and **managing cloud resources**. You can also use IAM for access control to **invoke Cloud Run services**, which also works well for service-to-service communication.
- By default, only users or identities with the **owner** or **editor roles** on a **project** can **create**, **update**, **delete**, or **invoke Cloud Run services** and **jobs**.
- Also, project owners and identities with the **Cloud Run Admin role** (`roles/run.admin`), can **modify IAM policies** on the **project** or **individual Cloud Run service or job**.
- To make a **Cloud Run service publicly accessible**, you can **allow unauthenticated invocations to the service**. You do this by **assigning** the **IAM Cloud Run Invoker role** to the `allUsers` **member type** on the **service**. To configure authentication by assigning this role, you must have the required permission which is included in the project Owner and Cloud Run Admin roles.
- You can also use the `–allow-unauthenticated` option with the `gcloud run deploy` command when you deploy your service.
- You can make a service publicly accessible using the Google Cloud console, the gcloud CLI, a YAML configuration file, or Terraform. 

`gcloud run services add-iam-policy-binding my-service –-member="allUsers" --role="roles/run.invoker"`

```mermaid
flowchart LR
    %% Public User
    PublicUser(("Public<br/>user"))

    %% Authorization Boundary
    subgraph Auth["Authorization"]
        direction LR
        subgraph Binding["Policy binding"]
            direction TB
            subgraph MemberBox["Member"]
                AllUsers(["allUsers"])
            end
            subgraph RoleBox["Role"]
                Role["Cloud Run Invoker"]
            end
        end

        Policy["IAM Policy"]
    end

    %% Attachment and Resource
    Attach(("📎"))
    Resource["Cloud resource<br/>(Cloud Run service)"]

    %% Connections
    PublicUser -->|"Member of"| Binding
    Binding -->|"Part of"| Policy
    Policy ---|"Attached to"| Attach
    Attach --> Resource

    %% Dashed Unauthenticated Invocation Link
    PublicUser -.->|"Unauthenticated service invocation"| Resource

    %% Styling to match the image
    classDef identityStyle fill:#f29900,stroke:#e37400,color:#ffffff;
    classDef authBox fill:#ffffff,stroke:#dadce0,color:#202124;
    classDef bindingBox fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef innerBox fill:#e8eaed,stroke:#dadce0,color:#202124;
    classDef memberIdStyle fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef roleStyle fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef policyStyle fill:#4285f4,stroke:#1a73e8,color:#ffffff;
    classDef attachStyle fill:#188038,stroke:#188038,color:#ffffff;
    classDef resourceStyle fill:#1a73e8,stroke:#1557b0,color:#ffffff;

    class PublicUser identityStyle;
    class Auth authBox;
    class Binding bindingBox;
    class MemberBox,RoleBox innerBox;
    class AllUsers memberIdStyle;
    class Role roleStyle;
    class Policy policyStyle;
    class Attach attachStyle;
    class Resource resourceStyle;

```

### **5.8 Controlling access to services and jobs**

To **control access** to **individual Cloud Run services** or **jobs**:

- **Add** a **principal** to a **service** or **job** with the desired role. You can add individual users or principals (identities) to a Cloud Run service or job with the desired roles and permissions in the Google Cloud console, or with the `gcloud run [services | jobs] add-iam-policy-binding` command.
    - For example, to **invoke** a **Cloud Run service** with a **service account**, you can grant the invoke permission to the member account with this gcloud CLI command:

```bash
gcloud run services add-iam-policy-binding my-service –-member=MEMBER_TYPE –-role=role
gcloud run services add-iam-policy-binding my-service –-member=serviceAccount:sa_email –-role=roles/run.invoker
```

- **Remove** a **principal** from a **role** for a **service** or **job**. To remove principals from a role for a service or job, use the console or the `gcloud run [services | jobs] remove-iam-policy-binding` command.

```bash
gcloud run jobs remove-iam-policy-binding my-job –-member=MEMBER_TYPE –-role=role
```

- To **control access** to **all Cloud Run services** or **jobs** in a **project**, use **project-level IAM**. To grant access to principals on all services and jobs in a project, you can use project-level IAM with the gcloud projects add-iam-policy-binding command.

```bash
gcloud projects add-iam-policy-binding my-project-id –-member=MEMBER_TYPE –-role=role
```

### **5.9 Controlling network access**

- In addition to the **IAM authentication methods** discussed previously, **network ingress settings** is another way to **manage access to a service**.
- These methods are **independent** of each other, but for a layered approach to managing access, you can use both.
- To **control network access** to your service, **Cloud Run** provides **three ingress settings** at the **service level**:

    - **All** - This is the **least restrictive default setting**, that **allows all requests** including those sent directly **from the internet** to the default `run.app` URL or **custom domain** of your service.
    - **Internal** - This is the **most restrictive setting**, that only allows requests from:
        
        - **Internal HTTP(S) load balancer**
        - **Resources** that are **allowed by any VPC Service Controls perimeter** that contains your **Cloud Run service**. [VPC Service Controls](https://docs.cloud.google.com/vpc-service-controls/docs/overview?hl=en) is a Google Cloud feature that lets you set up a secure perimeter to guard against data exfiltration. Both the default run.app URL and custom domains are subject to VPC Service Controls.
        - **VPC networks** in the **same project or VPC Service Controls perimeter** as your Cloud Run service.
        - **Google Cloud services:** **Cloud Tasks**, **Eventarc**, **Pub/Sub**, and **Workflows** if they are in the **same project** or **VPC SC perimeter** as your Cloud Run service. Requests from these sources stay within the Google network, even if they access your service at the run.app URL.
        - Requests from other sources, including the internet, cannot reach your service at the run.app URL or custom domains.
    
    - **Internal and Cloud Load Balancing** - allows requests from:

        - **Resources** that are **allowed** by the **more restrictive Internal setting**.
        - **External HTTP(S) load balancer**, but not directly from the internet.

- For more details on using **VPC service controls with Cloud Run**, view the [documentation](https://docs.cloud.google.com/run/docs/securing/using-vpc-service-controls?hl=en).

```mermaid
flowchart LR
    %% Column 1: All
    subgraph All["All"]
        direction TB
        URLs["https://*.run.app<br/>https://your.domain"]
        Internet1(("https://"))
        CR1["Cloud Run<br/>service"]
        NoteAll["Least restrictive<br/>Public internet access allowed."]

        URLs -.-> CR1
        Internet1 --> CR1
        CR1 ~~~ NoteAll
    end

    %% Column 2: Internal
    subgraph Internal["Internal"]
        direction TB
        IntLB["Internal<br/>HTTP(S)<br/>Load<br/>Balancer"]

        subgraph VPCSC["VPC SC"]
            direction TB
            VPC["VPC"]
            CR2["Cloud Run<br/>service"]
            Src["Internal Services<br/>(Logs, Pub/Sub, Cloud Scheduler, etc.)"]

            VPC --> CR2
            Src --> CR2
        end

        NoteInt["Most restrictive"]

        IntLB --> CR2
        VPCSC ~~~ NoteInt
    end

    %% Column 3: Internal and Cloud Load Balancing
    subgraph Hybrid["Internal and Cloud Load Balancing"]
        direction TB
        Internet2(("https://"))
        ExtLB["External<br/>HTTP(S)<br/>Load<br/>Balancer"]
        Internet3(("https://"))
        CR3["Cloud Run<br/>service"]
        NoteHyb["Requests are not allowed<br/>directly from the internet."]

        Internet2 --> ExtLB
        ExtLB --> CR3
        Internet3 -.-x|"Blocked"| CR3
        CR3 ~~~ NoteHyb
    end

    %% Visual separation matching the '+' sign
    Internal ~~~|"+"| Hybrid

    %% Styling to match the image
    classDef colBox fill:#f1f3f4,stroke:#dadce0,color:#1a73e8;
    classDef vpcBox fill:#ffffff,stroke:#3c4043,stroke-dasharray: 5 5,color:#202124;
    classDef crStyle fill:#d2e3fc,stroke:#4285f4,color:#202124;
    classDef intLbStyle fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef extLbStyle fill:#188038,stroke:#137333,color:#ffffff;
    classDef netStyle fill:#ffffff,stroke:#3c4043,color:#e37400;
    classDef textOnly fill:none,stroke:none,color:#202124;

    class All,Internal,Hybrid colBox;
    class VPCSC vpcBox;
    class CR1,CR2,CR3 crStyle;
    class IntLB intLbStyle;
    class ExtLB extLbStyle;
    class Internet1,Internet2,Internet3 netStyle;
    class URLs,NoteAll,NoteInt,NoteHyb,VPC,Src textOnly;
```

*This diagram compares the **three Cloud Run ingress network access settings** — All (public internet), Internal (restricted to VPC and internal load balancing), and Internal and Cloud Load Balancing (blocking direct internet requests in favor of load-balanced traffic).*


### **5.10 Connecting to a VPC network**

- A **Virtual Private Cloud (VPC) network** is a virtual version of a physical network, implemented **inside Google's production network**.
- It’s a **global resource** that consists of a **list** of r**egional virtual subnetworks (subnets)** in data centers, all connected by a **global wide area network**.
- To **connect** a **Cloud Run** service or job directly to your **VPC network** to access VM instances, Memorystore instances, and other resources with an internal IP address, use **Serverless VPC Access**. A Serverless VPC Access connector is a **resource that handles traffic** between your **Cloud Run** service or job and your **VPC network**.

- With Serverless VPC Access, you can send requests and receive responses to and from your VPC network using **internal DNS and internal IP addresses**, so that traffic is not exposed to the internet.
- To configure Serverless VPC Access:
    - **Enable** the **Serverless VPC Access API**.
    - Create a **Serverless VPC Access connector** in your **Google Cloud project**.
    - **Attach** the **connector to a VPC network** and **region**.
        - The **region** that is configured for the **connector** must **match** the **region where your service or job is deployed**.
        - Configure the connector with an **unused /28 subnet** or **non-overlapping /28 CIDR range**. The subnet or CIDR range must be used exclusively by the connector and no other resources.
        - You can create a connector in the Google Cloud console, with the Google Cloud CLI, or with Terraform.
    - **Configure** your **Cloud Run** service or job to **use the connector**.
        - You can do this in the Google Cloud console, with the Google Cloud CLI, YAML file, or Terraform. For an internal Cloud Run service, you should set all egress from the service to use the VPC connector
        - You can also restrict your connector’s access to the resources in your VPC network with firewall rules. 
        
[Compare Direct VPC egress and VPC connectors](https://docs.cloud.google.com/run/docs/configuring/connecting-vpc?hl=en)

```bash
gcloud run deploy my-service --image my-image --vpc-connector my-connector
```

### Summary:
- **Identity and Access Management (IAM)** is a Google Cloud **service** that lets you **create** and **manage permissions** for **Google Cloud resources**.
- To **authorize calls made to Google Cloud APIs**, IAM uses **policies** that are **attached to resources**.
- To **control access**, you can **add individual users or principals (identities)** to a **Cloud Run** service or job with the desired **roles** and **permissions**.
- To **control network access to your service**, configure **Cloud Run ingress settings** at the service level.
- To **connect** a **Cloud Run** service or job directly to your **VPC network** to access VM instances, Memorystore instances, and other resources with an internal IP address, use **Serverless VPC Access**.

---

## **6. Service Accounts and Identity**

- **GCP** is a **collection of APIs** that let you **create virtual resources**
- You **invoke** these **APIs** from your **Cloud Run application code** with **client libraries**
- Cloud Run services use **service accounts** to **invoke GCP APIs**

### **6.1 Example GCP APIs**

Here are some examples of GCP products with an example API call operation:

- Cloud Build: submit a build
- Cloud Run: create a service
- Compute Engine: start a VM
- Artifact registry: push a container image
- Cloud SQL: create an instance
- Cloud Storage: create a bucket

To interact with these services APIs, you can use the gcloud CLI, the web console, a client library or any other process that calls the API, like Terraform

### **6.2 Example API call from an application**

- Here is an example API call from an application using a client library.
- **Pub/Sub** is a **message broker service** on Google Cloud that you can use to **send messages** between services **asynchronously**.
- To publish a message to Pub/Sub from a Python application, you would use the **pubsub client library** as shown in the sample code. The **client library handles the API call** to `pubsub.googleapis.com`.
- For most Google Cloud services, there are client libraries available for Go, Java, Node.js, Python, Ruby, PHP, C# and C++ programming languages. [https://cloud.google.com/apis/docs/cloud-client-libraries](https://cloud.google.com/apis/docs/cloud-client-libraries)

```pyton
from google.cloud import pubsub_v1

## initialise the client object to communicate with GCP Pub/Sub
publisher = pubsub_v1.PublisherClient() 

## API call
publisher.publish(topic_path, data) 
```

```mermaid

flowchart LR
    %% Your Application
    subgraph App["Your application"]
        direction TB
        subgraph Flow[" "]
            direction LR
            Code["Your code"] -->|"Publish<br/>message"| Client["Client library"]
        end
    end

    %% Google Cloud
    subgraph GCP["Google Cloud"]
        direction TB
        API["Pub/Sub<br/>API"]
        Endpoint["https://pubsub.googleapis.com"]
        API ~~~ Endpoint
    end

    %% Connections
    Client -->|"API call"| API
    Note -.-> Client

    %% Styling to match the image
    classDef appBox fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef innerInvisible fill:none,stroke:none;
    classDef orangeBox fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef codeBox fill:#dadce0,stroke:#bdc1c6,color:#202124;
    classDef gcpBox fill:#e8f0fe,stroke:#d2e3fc,color:#202124;
    classDef apiStyle fill:#1a73e8,stroke:#1557b0,color:#ffffff;
    classDef textOnly fill:none,stroke:none,color:#3c4043;

    class App appBox;
    class Flow innerInvisible;
    class Code,Client orangeBox;
    class Snippet codeBox;
    class GCP gcpBox;
    class API apiStyle;
    class Endpoint,Note textOnly;

```

### **6.3 Publishing a message requires authorisation**

- In the example, the **application code** uses the **Pub/Sub client library** to send an **API call** to `pubsub.googleapis.com`. **IAM** will **inspect the request** and **identify your application** by the **credentials** of the API requests
-  Now that **IAM** has the identity, it will need to figure out **what operations are allowed** for the **identity** to perform on the **Pub/Sub topic**.
- **IAM** achieves this by **checking the policy bindings** in an **IAM policy** you **attach** to the **Pub/Sub topic**.

```mermaid
flowchart LR
    %% Your Application
    subgraph App["Your application"]
        direction TB
        Code["Code +<br/>Client library"]
    end

    %% IAM
    subgraph IAMBox["IAM"]
        direction TB
        Gate["Barrier / Auth Check"]
    end

    %% Policy and Attachment
    Policy["IAM Policy"]
    Attach(("📎"))

    %% Google Cloud
    Endpoint["https://pubsub.googleapis.com"]
    subgraph GCP["Google Cloud"]
        direction TB
        API["Pub/Sub<br/>API"]
        Topic["Pub/Sub Topic"]
        API --> Topic
    end

    %% Connections
    Code -->|"API call<br/>Publish message"| IAMBox
    IAMBox -->|"Reject (if not authorized)"| Code
    IAMBox -->|"Check IAM<br/>policy"| Policy
    Policy --> Attach
    Attach -->|"attached to"| Topic
    IAMBox --> API

    %% Visual alignment for endpoint label
    Endpoint ~~~ GCP

    %% Styling to match the image
    classDef appBox fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef orangeBox fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef iamBox fill:#e8eaed,stroke:#dadce0,color:#202124;
    classDef gateStyle fill:#9aa0a6,stroke:#5f6368,color:#ffffff;
    classDef policyStyle fill:#4285f4,stroke:#1a73e8,color:#ffffff;
    classDef attachStyle fill:#188038,stroke:#188038,color:#ffffff;
    classDef gcpBox fill:#e8f0fe,stroke:#d2e3fc,color:#202124;
    classDef apiStyle fill:#1a73e8,stroke:#1557b0,color:#ffffff;
    classDef textOnly fill:none,stroke:none,color:#202124;

    class App appBox;
    class Code orangeBox;
    class IAMBox iamBox;
    class Gate gateStyle;
    class Policy policyStyle;
    class Attach attachStyle;
    class GCP gcpBox;
    class API,Topic apiStyle;
    class Endpoint textOnly;

    %% Edge styling (green for allowed, red for check/reject)
    linkStyle 1 stroke:#d93025,stroke-width:2px;
    linkStyle 2 stroke:#d93025,stroke-width:2px;
    linkStyle 5 stroke:#188038,stroke-width:2px;
    linkStyle 0 stroke:#5f6368,stroke-width:2px;
```

### **6.4 Policy binding**

- A **policy binding** binds one or more members (**identities**) to a **single role**. 
- A **role** contains a **set of permissions** that allows the member identity to **perform specific actions on GCP resources**. For example, the **Pub/Sub Publisher role** includes the `pubsub.topics.publish` permission that provides access to publish messages to a topic
- **IAM** supports the following **types of identities**:
    - **Human identities**: your GCP account is a human identity which you use to sign in to GCP. Your Google account can also be part of a group or a domain. They correspond to **user accounts**
    - **Service account**: used by **machines** or **applications**. Examples of machines with a service identity are a VM, a Cloud Run service, a Cloud Run function or other services
    - **All users**: a special identifier to **allow everyone** or **allow public access** to a service on GCP
- A **member** can be **attached** to **multiple policy bindings** in an **IAM policy**, enabling that mamber to have **more than one role** 

### **6.5 Service account**

- A **service account** is a special **type of identity** that is meant to be used by **machines**, **applications** or **services**
- It is **identified** by its **email address**, which is **unique** to the account
- Service accounts differ from user accounts in a few key ways:
    - It does **not** have a **password** and **can't sign in** using a browser or cookies
    - You can let other users or service accounts act on behalf of a service account
    - Service accounts are **not** members of your Google Workspace domain, unlike user accounts, although you can add them to groups

#### Service account usage

- If you run code somewhere, for example on a VM, in a Cloud Run service or as a part of a build in Cloud Build, you have access to a **built-in service account**
- If you use one of the **client libraries** to **connect** to **GCP APIs**, the libraries will **automatically use** the **built-in service account** for **authentication**
- You can always **replace** the built-in service account with your own **user-managed service account**, which is recommended

Google Cloud recommends replacing built-in (default) service accounts with your own user-managed service accounts primarily for **security** and **access control**. Here are the main reasons:

* **Principle of Least Privilege:** By default, many built-in service accounts (like the Compute Engine default service account used by Compute Engine and Cloud Run) are granted the overly broad **Editor** role on your entire project. With a user-managed service account, you can grant *only* the exact permissions that specific service needs (e.g., only `Pub/Sub Publisher` on a single topic).
* **Smaller Blast Radius (Isolation):** If you run multiple services (e.g., three different Cloud Run services and a VM) using the same default service account, they all share the exact same permissions. If one service is compromised, the attacker gets access to everything the other services can do. Giving each workload its own user-managed service account isolates them from each other.
* **Safer Permission Changes:** Modifying or revoking permissions on a default service account can accidentally break other services in your project that happen to rely on it. With a dedicated user-managed account, you can safely update or delete permissions without unexpected side effects.
* **Better Auditing & Logging:** When you look at Cloud Audit Logs to see what accessed a resource or made an API call, dedicated service accounts make it immediately obvious *which* specific application or service performed the action, rather than everything showing up under the same generic default account.

### **6.6 Service accounts in Cloud Run**

- Every Cloud Run service/job is linked to a service account, known as the **service identity**
- By **default**, **Cloud Run services/jobs** run as the **default Compute Engine service account** with the **Editor role**: `PROJECT_NUMBER-compute@developer.gserviceaccount.com`
- It's **recommended** to use a **user-managed service account** with the **most minimal set of permissions** required for the service to perform its functions
- A best practice is to use **a service account for each service identity** and **grant selective permissions** to the account

### **6.7 Service identity on Cloud Run**

- In practice, a **container with your application runs** as part of a **Cloud Run service**
- If you use a **client library** in your **application code** to **publish a message to a Pub/Sub topic**, the **library automatically requires** appropriate **tokens** to **authenticate** your code's requests using the **service's runtime service account**. When accessing most Google APIs, **OAuth 2.0 access tokens** are used
- The **access token** is used to **call the pub/Sub API**
- **IAM verifies** the **access token** and uses the **identity** in the access token to **check** if there is a **policy binding** with the **required roles** to publish a message to the attached Pub/Sub topic

```mermaid
flowchart LR
    %% Cloud Run Service
    subgraph CR["Cloud Run service"]
        direction TB
        subgraph Container["Container"]
            direction TB
            AppCode["Application<br/>code"] -->|"Call"| ClientLib["Client library"]
        end
        SA["Service<br/>account"]
        ClientLib -->|"Authenticate with"| SA
    end

    %% IAM
    subgraph IAMBox["IAM"]
        direction TB
        Gate["Barrier / Auth Check"]
    end

    %% Policy and Attachment
    Policy["IAM Policy"]
    Attach(("📎"))

    %% Google Cloud
    Endpoint["https://pubsub.googleapis.com"]
    subgraph GCP["Google Cloud"]
        direction TB
        API["Pub/Sub<br/>API"]
        Topic["Pub/Sub Topic"]
        API --> Topic
    end

    %% Connections
    Container -->|"Access token<br/>API call<br/>Publish message"| IAMBox
    IAMBox -->|"Check IAM<br/>policy"| Policy
    Policy --> Attach
    Attach -->|"attached to"| Topic
    IAMBox --> API

    %% Visual alignment for endpoint label
    Endpoint ~~~ GCP

    %% Styling to match the image
    classDef crBox fill:#e8f0fe,stroke:#d2e3fc,color:#202124;
    classDef containerBox fill:#f1f3f4,stroke:#5f6368,color:#202124;
    classDef orangeBox fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef saStyle fill:#feefc3,stroke:#f9ab00,color:#202124;
    classDef iamBox fill:#e8eaed,stroke:#dadce0,color:#202124;
    classDef gateStyle fill:#9aa0a6,stroke:#5f6368,color:#ffffff;
    classDef policyStyle fill:#4285f4,stroke:#1a73e8,color:#ffffff;
    classDef attachStyle fill:#188038,stroke:#188038,color:#ffffff;
    classDef gcpBox fill:#e8f0fe,stroke:#d2e3fc,color:#202124;
    classDef apiStyle fill:#1a73e8,stroke:#1557b0,color:#ffffff;
    classDef textOnly fill:none,stroke:none,color:#202124;

    class CR crBox;
    class Container containerBox;
    class AppCode,ClientLib orangeBox;
    class SA saStyle;
    class IAMBox iamBox;
    class Gate gateStyle;
    class Policy policyStyle;
    class Attach attachStyle;
    class GCP gcpBox;
    class API,Topic apiStyle;
    class Endpoint textOnly;

    %% Edge styling
    linkStyle 2 stroke:#5f6368,stroke-width:2px;
    linkStyle 3 stroke:#d93025,stroke-width:2px;
    linkStyle 6 stroke:#188038,stroke-width:2px;
```

### **6.8 Service to service communication**

- If your **application** uses **multiple Cloud Run services**, these services likely need to communicate with each other. This **communication** could be either **synchronous** or **asynchronous**. Many of these services may be private and therefore require credentials for access
- For **asynchronous communication**, you can use various **GCP services**:
    - **Cloud Tasks**: Use this when you need to **send a specific HTTP request** or **background job** to a **single target endpoint** with **precise control** over **execution time**, **rate limiting**, and **retries**.
    - **Pub/Sub**: Use this for h**igh-throughput**, **event-driven messaging** where **one or more publishers** broadcast events to **multiple independent subscribers** in **real time**.
    - **Cloud Scheduler**: Use this as a **fully managed cron job** to trigger HTTP endpoints, Pub/Sub topics, or App Engine tasks on a **recurring time-based schedule**.
    - **Eventarc**: Use this to **automatically route events** from over a hundred **Google Cloud services** (like Cloud Storage or Audit Logs) or custom sources directly to your Cloud Run services or workflows.
- For **synchronous communication**, your **service calls another service's endpoint URL** directly over **HTTP**. It is best practice to **use IAM** and an **individual service identity** for the **calling service**. The service account is granted the **minimum set of permissions** required
- To set up a service account, you configure the receiving service to accept requests from the calling service by making the **calling service's account** a **principal** on the **receiving service**. Then you **grant** that **service account** the **Cloud Run Invoker** (`roles/run.invoker`) **role**.
    - In Google Cloud IAM, a **principal** (formerly called a member) is simply an **identity** that you can **grant access to**—such as a Google account, a group, or a service account. In the example, it means **adding the calling service's service account email address to the receiving service's IAM policy** (list of allowed identities)
    - You can do this in the Google Cloud console, with the gcloud CLI or with Terraform: 

```bash    
gcloud run services add-iam-policy-binding RECEIVING_SERVICE
--member='serviceAccount:CALLING_SERVICE_IDENTITY' --role='roles/run.invoker'
```

- The **request** made by the **calling service** must present **proof** of this **identity** in the form of **Google-signed** [**Open ID Connect**](https://openid.net/developers/how-connect-works/) **token**
- **Open ID Connect** is an i**dentity protocol based on OAuth 2.0** that enables identity verification of a client based on the authentication performed by an authorisation server. It's also used to obtain basic profile information about the client
- One way to **acquire** this **ID token** is to use the **Google authentication client libraries** in your calling service's application code
- In the **receving service**, your application code can use **Google's authentication libraries** to **parse** the **request** and **extract/verify information** from the ID token.


### Summary:
- An IAM policy contains a lit of policy bindings that bind members to a role. To authorise API and service calls, IAM reads the IAM policy that is attached to a resource
- A service account is a type of member identity that is used by machines, applications or services
- Every Cloud Run service or job is linked to a service account
- use a user-managed service account for each Cloud Run service with a minimum set of permissions

---

## **7. Resource Hierarchy**

- **GCP resources** are **organized hierarchically**. A **GCP project** is your **primary means** to organize resources, where **every resource** needs to be **in a project**
- A cloud resource can be, for example, a Cloud Task Queue, a Cloud Run service or a Compute Engine VM
- The **organization resource** is the **root node** of the **resource hierarchy**. It provides **central visibility and control** over every other resource that belongs to the organization
- An **additional optional grouping** mechanism under the organization node is the **folder**. Folders can be mapped to departments, teams or business units within an organization
- The **project** is the **base-level entity** for organizing resources. It's **required** to **create resources**, use **Cloud APIs** and **services**, **manage permissions**, **enable billing**, etc... You can organize projects into folders
- Each **resource** has exactly **one parent** (except for the top organization node, which has none)

```mermaid
flowchart TD
    %% Hierarchy Nodes
    Org["Organization"]
    Folder["Folder"]
    Project["Project"]

    %% Resources
    Tasks["Cloud Tasks queue"]
    CR["Cloud Run Service"]
    GCE["Compute Engine<br/>virtual machine"]

    %% Connections
    Org --> Folder
    Folder --> Project
    Project --> Tasks
    Project --> CR
    Project --> GCE

    %% Styling to match the image
    classDef topStyle fill:#d2e3fc,stroke:#d2e3fc,color:#202124;
    classDef projectStyle fill:#1a73e8,stroke:#1557b0,color:#ffffff;
    classDef resourceStyle fill:#f1f3f4,stroke:#dadce0,color:#202124;

    class Org,Folder topStyle;
    class Project projectStyle;
    class Tasks,CR,GCE resourceStyle;
```

### **7.1 Resource permissions**

- **Every resource** in the hierarchy has an **IAM policy**, and you can **grant permissions** on it using **policy bindings**
- A **policy binding** binds an **identity** to a **role** and **grants permissions** to that identity on that resource

### **7.2 Policy binding inheritance**

- If you add a **policy binding** to a **higher-level resource** in the **hierarchy**, it's **inherited by its lower-level resources**
- For example, the lower-level resources of a project, such as Pub/Sub topics, inherit policy bindings from their parent resource, the GCP project
- This is useful when you need to grant permissions to publish messages on all topics in a project (as opposed to a single topic)

```mermaid
flowchart TD
    %% Top Row: Project Level
    subgraph ProjectLevel[" "]
        direction LR
        PB_Top["Policy binding"] -->|"Add here"| Policy_Top["IAM Policy"]
        Policy_Top --- Attach_Top(("📎"))
        Attach_Top --- Project["Google Cloud<br/>project"]
    end

    %% Bottom Row: Child Resources
    subgraph ChildLevel[" "]
        direction LR
        PB_Left["Policy binding"]
        Policy_Left["IAM Policy"]
        Attach_Left(("📎"))
        Topic_Left["Pub/Sub topic"]

        Topic_Right["Pub/Sub topic"]
        Attach_Right(("📎"))
        Policy_Right["IAM Policy"]
        PB_Right["Policy binding"]

        Policy_Left --- Attach_Left --- Topic_Left
        Topic_Right --- Attach_Right --- Policy_Right
    end

    %% Inheritance & Hierarchy Connections
    Policy_Top -->|"Policy binding inherited"| PB_Left
    Policy_Top -->|"Policy binding inherited"| PB_Right
    PB_Left --> Policy_Left
    PB_Right --> Policy_Right

    Project -->|"Child resources"| Topic_Left
    Project -->|"Child resources"| Topic_Right

    %% Styling to match the image
    classDef invisibleBox fill:none,stroke:none;
    classDef pbStyle fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef policyStyle fill:#4285f4,stroke:#1a73e8,color:#ffffff;
    classDef attachStyle fill:#188038,stroke:#188038,color:#ffffff;
    classDef projectStyle fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef topicStyle fill:#f1f3f4,stroke:#dadce0,color:#202124;

    class ProjectLevel,ChildLevel invisibleBox;
    class PB_Top,PB_Left,PB_Right pbStyle;
    class Policy_Top,Policy_Left,Policy_Right policyStyle;
    class Attach_Top,Attach_Left,Attach_Right attachStyle;
    class Project projectStyle;
    class Topic_Left,Topic_Right topicStyle;

    %% Edge styling (orange for inheritance, gray for resource hierarchy)
    linkStyle 0,7,8,9,10 stroke:#e37400,stroke-width:2px;
    linkStyle 11,12 stroke:#9aa0a6,stroke-width:2px;
```

### **7.3 Effective IAM policy**

- When **IAM evaluates access to a resource**, it evaluates policy bindings from the parent resource (and their parent) as well. The effective **IAM policy** on the resource includes those **bindings** that are **granted to a parent** which you **cannot take away**. 

```mermaid
flowchart TD
    subgraph Effective["Effective IAM policy"]
        direction TB
        Top["🟧<br/>Policy bindings"]
        Bottom["🟧 + 🟨 🟨<br/>Policy bindings"]
        Top -->|"Policy binding<br/>inheritance"| Bottom
    end

    %% Styling to match the image
    classDef effectiveBox fill:#feefc3,stroke:#f9ab00,color:#202124;
    classDef innerBox fill:#ffffff,stroke:#ffffff,color:#202124;

    class Effective effectiveBox;
    class Top,Bottom innerBox;

    %% Edge styling
    linkStyle 0 stroke:#e37400,stroke-width:2px;
```

### Summary:
- **GCP resources** are organised into a **hierarchy**, with the **project** as the **base-level entity** for organisation resources
- Resources inherit policy bindings from their parent and all their ancestors
- Permissions granted at a higher level in the hierarchy can't be taken away at a lower level

---


## **8. Principle of least privilege**

### **8.1 Types of IAM roles**

There are **3 types of roles** in **IAM**:

- **Basic**: **Admin**, **Writer** and **Reader** (legacy: **Owner**, **Editor**, **Viewer**)
    - Very **powerful roles** with **permissions** that **span all services**
    - Do **not** grant these roles by default in **production environments**. Instead **grant** the **most limited predefined** or **custom roles** that meet your needs  
- **Predefined**: 
    - **Granular roles** to use a **specific service/resource**
    - **Managed by GCP**
    - e.g.: Cloud Run Admin, Pub/Sub Publisher, Cloud Tasks Enqueuer
- **Custom**:
    - They provide **granular access** to a **user-specified** list of **permissions** 

### **8.2 Default service account in Cloud Run**

- If you **deploy a Cloud Run service** and do not specify a service account, a default SA is used: the **Compute Engine Default SA** (`PROJECT_NUMBER-compute@developer.gserviceaccount.com`), which has the **broad Editor role** on the **project**
- Because of policy binding inheritance, the **default service account** has **read** and **write permissions** on **most resources** in your **project**.
- While convenient, it’s an **inherent security risk** as resources can be created, modified, or deleted with this service account.

### **8.3 Use the principle of least privilege**

To mitigate the security risk due to the use of the Compute Engine SA, you should:

1. Create a **new user-managed SA** (`SERVICE_ACCOUNT_NAME@PROJECT_ID.iam.gserviceaccount.com`) for a **Cloud Run service**
    - You can create a SA in GCP using the console or with gcloud CLI
2. **Configure the SA** as the **Cloud Run service's identity**
    - You can set the service account for a Cloud Run service when you create or update a service, and when you deploy a new service revision. This can be done in the Google Cloud console, the gcloud CLI, a YAML file, or with Terraform.
3. Add **policy bindings** for this **identity** with **predefined** or **custom roles** on resources that your service needs to access
    - By default a new SA does not have any permissions. You’ve just created it, and it doesn’t appear in any policy binding. If you call any Google Cloud API from code that runs as part of the Cloud Run service, the call will be rejected by IAM.
    - To grant the service account permissions, you add a policy binding with the appropriate role for the service account member, to the IAM policy that is attached to the required resource.
    - For example, to enable your Cloud Run service to publish a message to a Pub/Sub topic, add a policy binding with the role Pub/Sub Publisher to the IAM policy that’s attached to the topic. 

```bash
gcloud pubsub topics add-iam-policy-binding my-topic \
–-member="my-service-account-email" –-role="roles/pubsub.publisher"
```

[Introduction to service identity](https://docs.cloud.google.com/run/docs/securing/service-identity)


### Summary:
- A Cloud Run service has access to a default service account.
- Google client libraries use the default service account to call Google Cloud APIs.
- The default service account has the Editor basic role, which has broad permissions across all services.
- In production environments, you must replace the default service account with a user-managed per-service account with predefined roles.

---

## **9. LAB: Implementing Least Privilege IAM Policy Binding in Cloud Run [APPRUN]**

[https://www.skills.google/paths/19/course_templates/559/labs/564957](https://www.skills.google/paths/19/course_templates/559/labs/564957)

### Overview

- The **principle of least privilege** states that a **resource** should only have **access** to the **exact set of resources it needs** in order to function. For example, if a service is performing an automated database backup, the service should be restricted to read-only permissions on exactly one database. Similarly, if a service is only responsible for encrypting data, it should not have permissions for decrypting data.

- In **Cloud Run**, if a **service** is **deployed without specifying a service account**, a **default service account** is used. The default service account used is the **Compute Engine service account** which has the **broad Editor role** on the **project**. Because of policy binding inheritance, this service account has **read and write permissions on most resources** in your project. While convenient, it's an **inherent security risk** as resources can be created, modified, or deleted with this service account.

- To **mitigate** this **risk** and implement the principle of least privilege, you should **create a service account** that serves as the **service's identity**, and **grant** the **minimum set of permissions to the account** that are required for the service's functionality.

### Objectives:
1. Configure your environment and enable the Cloud Run API
2. Create and deploy a public Cloud Run service
3. Test the service with unauthenticated requests
4. Create a service account with minimum permissions
5. Use the gcloud CLI to authenticate with the SA and invoke a Cloud Run service
6. Implement least privilege by granting the minimum set of permissions required to invoke a service on Cloud Run

### Task 1: Configure the environment

Set up the **environment variables** in Cloud Shell to make the provisioning process more flexible

```bash
# enable Cloud Run API
gcloud services enable run.googleapis.com

# create a LOCATION env variable
LOCATION=REGION

# set the default Cloud Run region
gcloud config set run/region $LOCATION
```

### Task 2: Create and deploy a public service

Quickway Parking has a Cloud Run billing service that they would like to make more secure. You will need to:

- Deploy the billing service from an image
- Test the service by invoking it without any authentication 

### Deploying with Cloud Run
The Quickway dev team already has an image of the billing application available on GCP.

1. **Deploy** the billing **application image** to **Cloud Run**

```bash
gcloud run deploy billing-service \
    --image gcr.io/qwiklabs-resources/gsp723-parking-service \
    --region $LOCATION \
    --allow-unauthenticated
```

2. Assign the **URL** of the **new service** to an **env variable**

```bash
BILLING_SERVICE_URL=$(gcloud run services list \
    --format='value(URL)' \
    --filter="billing-service")
```

3. Invoke the service without any authorization

```bash
curl -X POST -H "Content-Type: application/json" $BILLING_SERVICE_URL -d '{"userid": "1234", "minBalance": 100}'
```

4. Check in the **logs** the entries containing `minBalance`:

```bash
gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="billing-service" AND "minBalance"' \
    --limit=10 \
    --format="table(tiemstamp, textPayload, jsonPayload)"
```

5. View the permissions (IAM policy) for Cloud Run service `billing-service`:

```bash
gcloud run services get-iam-policy billing-service --region=$LOCATION
```

In the output, you'll see the IAM policy bindings attached to the service. Because it was deployed with `--allow-unauthenticated`, it will show `allUsers` granted the `roles/run.invoker` **role**.

By **removing** the `--allow-unauthenticated` **permission** you can use the **Cloud Run default permissions** to **secure the service**, or you can explicitly specify the `no-allow-unauthenticated `**permission**. By making these changes, the Security team will be a lot happier with the overall design.

With Google Cloud, always try to use **least privilege permissions** in your solution

### Task 3: Authenticating service requests

The team updates the application design:

- **Remove unauthenticated public access** to the billing service.
- **Create a new service account** with appropriate permissions to **invoke the billing service**.

```mermaid
flowchart TB
    %% BEFORE: Unauthenticated public access
    subgraph Before["Before: Public / Unauthenticated (--allow-unauthenticated)"]
        direction LR
        U1["Users<br/>(allUsers)"]
        subgraph GCP1["Google Cloud — Microservices"]
            CR1["Billing service<br/>Cloud Run<br/>(Unauthenticated)"]
        end
        U1 -->|"Direct public access"| CR1
    end

    %% AFTER: Authenticated via Service Account
    subgraph After["After: Authenticated (--no-allow-unauthenticated)"]
        direction LR
        U2["Users<br/>(Identity)"]
        subgraph GCP2["Google Cloud"]
            direction LR
            SA["Service account<br/>(IAM)"]
            subgraph Micro["Microservices"]
                CR2["Billing service<br/>Cloud Run<br/>(Authenticated)"]
            end
            SA --> CR2
        end
        U2 --> SA
    end

    %% Styling to match the lab diagrams
    classDef boxStyle fill:#f8f9fa,stroke:#dadce0,color:#202124;
    classDef microStyle fill:#e8f0fe,stroke:#d2e3fc,color:#202124;
    classDef nodeStyle fill:#ffffff,stroke:#dadce0,color:#202124;
    classDef saStyle fill:#e8f0fe,stroke:#4285f4,color:#202124;
    classDef crUnauth fill:#fce8e6,stroke:#d93025,color:#202124;
    classDef crAuth fill:#e6f4ea,stroke:#188038,color:#202124;

    class Before,After,GCP1,GCP2 boxStyle;
    class Micro microStyle;
    class U1,U2 nodeStyle;
    class SA saStyle;
    class CR1 crUnauth;
    class CR2 crAuth;
```

#### Update the service to require authentication

Now that you understand more about the permissions used with Cloud Run, correct the authentication permissions applied to the Billing service:

1. **Delete** the **existing deployed service**:

```bash
gcloud run services delete billing-service
```

2. **Redeploy** the billing service with the correct configuration:

```bash
gcloud run deploy billing-service \
    --image gcr.io/qwiklabs-resources/gsp723-parking-service \
    --region $LOCATION \
    --no-allow-unauthenticated
```

Redeploying the service means it **no longer allows unauthenticated access** at its service URL. In addition, the **access permission** to **invoke the service** has been **removed**.

3. **Invoke** the billing service again:

```bash
curl -X POST -H "Content-Type: application/json" $BILLING_SERVICE_URL -d '{"userid": "1234", "minBalance": 100}'
```

The output is a permissions error since the service now requires authentication.

#### Grant permissions to the Billing Initiator service account

- To invoke the billing service you will need an **identity or service account** with appropriate **permissions**, and **bind** that **identity** to the **service**.

- Note: To enforce least-privilege IAM, the **Billing Initiator** (`billing-initiator`) **service account** has been pre-created in your project (`billing-initiator@<PROJECT_ID>.iam.gserviceaccount.com`).

- This can be done in the Google Cloud console, or with the gcloud command line interface.

```bash
# Get your current project ID
PROJECT_ID=$(gcloud config get-value project)

# Get the Billing Initiator service account email
BILLING_INITIATOR_EMAIL=$(gcloud iam service-accounts list \
    --filter="displayName:'Billing Initiator'" \
    --format="value(email)" \
    )

# Grant the Cloud Run Invoker role on the project
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${BILLING_INITIATOR_EMAIL}" \
    --role="roles/run.invoker" \
    --condition=None
```

The service account Billing Initiator now has the **authorization** to **invoke a Cloud Run service**, using an **IAM policy binding on your project**.

### Task 4: Invoke the service with authentication

Now that you have a service account with the appropriate permission, you can use it to invoke your Cloud Run service.

1. Get the service account identity email and save it in an environment variable:

```bash
BILLING_INITIATOR_EMAIL=$(gcloud iam service-accounts list \
   --filter="displayName:'Billing Initiator'" \
   --format="value(email)" \
   ); echo $BILLING_INITIATOR_EMAIL
```

2. Assign the URL of the billing service to an environment variable:

```bash
 BILLING_SERVICE_URL=$(gcloud run services list \
  --format='value(URL)' \
  --filter="billing-service")
```

3. To **authenticate** gcloud using the service account, **generate a key file**:

```bash
gcloud iam service-accounts keys create key.json --iam-account=${BILLING_INITIATOR_EMAIL}
```

4. Authorize access to Cloud Run with a service account:

```bash
gcloud auth activate-service-account --key-file=key.json
```

#### Invoke the services

1. Invoke the Cloud Run billing service with an identity token generated from the service account:

```bash
 curl -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
  $BILLING_SERVICE_URL -d '{"userid": "1234", "minBalance": 500}'
```

2. Check in the **logs** the entries containing `minBalance`:

```bash
gcloud config set account <STUDENT_EMAIL>

gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="billing-service" AND "minBalance"' \
    --limit=10 \
    --format="table(tiemstamp, textPayload, jsonPayload)"
```

### Task 5: Implement least privilege

- You've used a service account with the appropriate permissions to invoke a Cloud Run service that was previously accessible by anyone. But, have you used the absolute minimum privileges needed to call this specific service?

- To determine if this is true, deploy a second billing service which we will assume should be accessible only by other internal private services, such as Cloud Scheduler.

Here is a diagram of the requirements:

```mermaid
flowchart LR
    %% External Users
    Users["Users<br/>---<br/>Identity"]

    %% Google Cloud Boundary
    subgraph GCP["Google Cloud"]
        direction LR

        subgraph Triggers[" "]
            direction TB
            SA["Service account<br/>IAM"]
            Scheduler["Cloud<br/>Scheduler"]
        end

        subgraph Micro["Microservices"]
            direction TB
            BS1["Billing service<br/>Cloud Run<br/>---<br/>Authenticated"]
            BS2["Billing service 2<br/>Cloud Run<br/>---<br/>Internal"]
        end

        SA --> BS1
        Scheduler --> BS2
    end

    %% Connection
    Users --> SA

    %% Styling to match the image
    classDef gcpBox fill:#f8f9fa,stroke:#dadce0,color:#5f6368;
    classDef microBox fill:#e1f0ff,stroke:#c2dbff,color:#5f6368;
    classDef invisibleBox fill:none,stroke:none;
    classDef cardStyle fill:#ffffff,stroke:#dadce0,color:#202124;

    class GCP gcpBox;
    class Micro microBox;
    class Triggers invisibleBox;
    class Users,SA,Scheduler,BS1,BS2 cardStyle;

    %% Blue arrow styling
    linkStyle 0,1,2 stroke:#1a73e8,stroke-width:2px;
```

#### Deploy a second service

1. Create a LOCATION environment variable:

```bash
LOCATION=REGION
```

2. To simulate a second service, deploy the billing application image to Cloud Run:

```bash 
gcloud run deploy billing-service-2 \
  --image gcr.io/qwiklabs-resources/gsp723-parking-service \
  --region $LOCATION \
  --no-allow-unauthenticated
```

3. Assign the URL of the new service to an environment variable:

```bash 
BILLING_SERVICE_2_URL=$(gcloud run services list \
  --format='value(URL)' \
  --filter="billing-service-2")
```

#### Invoke the second service with the service account identity

1. Authorize access to Cloud Run with the same service account:

```bash
gcloud auth activate-service-account --key-file=key.json
```

2. Invoke the second Cloud Run service with an identity token generated from the service account:

```bash
curl -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
  $BILLING_SERVICE_2_URL -d '{"userid": "1234", "minBalance": 900}'
```

Why was this successful!? It's because when you created the service account, the **Cloud Run Invoker permissions were granted to this account on the project**. Because of inheritance, resources in the project such as the two Cloud Run services inherit those permissions, and as a result, the service account can be used to invoke the services.

#### Restrict service account permissions

To **fully implement least privilege**, the **service account** should **only be granted permissions on the service that it needs**.

You remove the permission previously granted to the service account on the project, and then add the appropriate permissions required to invoke the original billing service.

1. get the service account identity email and save it in an environment variable:

```bash
gcloud config set account <STUDENT_EMAIL>

BILLING_INITIATOR_EMAIL=$(gcloud iam service-accounts list --filter="Billing Initiator" --format="value(EMAIL)"); echo $BILLING_INITIATOR_EMAIL
```

2. Remove the permission on the service account for the project:

```bash
gcloud projects remove-iam-policy-binding $GOOGLE_CLOUD_PROJECT \
  --member=serviceAccount:${BILLING_INITIATOR_EMAIL} \
  --role=roles/run.invoker \
  --condition=None
```

3. Add the permission to the service account on the billing service:

```bash
gcloud run services add-iam-policy-binding billing-service --region $LOCATION \
  --member=serviceAccount:${BILLING_INITIATOR_EMAIL} \
  --role=roles/run.invoker --platform managed
```

#### Invoke the services

1. Invoke the first Cloud Run billing service with an identity token generated from the service account:

```bash
gcloud auth activate-service-account --key-file=key.json

curl -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
  $BILLING_SERVICE_URL -d '{"userid": "1234", "minBalance": 700}'
```

It takes a few seconds for the updated permissions to propagate, after which this invocation should be successful.

2. Try to invoke the second Cloud Run service with an identity token generated from the same service account::

```bash
curl -X POST -H "Content-Type: application/json" \
  -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
  $BILLING_SERVICE_2_URL -d '{"userid": "1234", "minBalance": 500}'
```

You should now receive a permissions error indicating that the service account has only the minimum set of permissions required to invoke the first service.

---

## **10. Secrets and environmental variables**

### **10.1 Environmental variables in Cloud Run**

- **Environment variables** are **key-value pairs** that can be used by your **service’s application code** to control functionality.
- When you set environment variables in Cloud Run, they are **injected into your application container** and are made **accessible** to your **code**.
- There are certain reserved environment variables that **cannot** be set. A list of these variables is documented in the [**container runtime contract**](https://docs.cloud.google.com/run/docs/container-contract?hl=en#env-vars).
- You can **set environment variables** when **creating** or **updating** a service or job, or when **deploying a new service revision**.
- You can **set default environment variables** in the container with the `ENV` statement in a **Dockerfile**. An environment variable set with the same name on a Cloud Run service or job overrides the value set in the default variable.

```bash
# service
gcloud run deploy my-service --image \
my-container-image-url \
--update-env-vars FOO=bar,BAZ=boo
```

```bash
# job
gcloud run jobs create my-job --image \
my-container-image-url \
--update-env-vars FOO=bar,BAZ=boo
```
### **10.2 Accessing environmental variables**

- To **access environment variables** in your **application code**, you use the **appropriate functions in library modules** that are available for your **programming language**.
- For example, to access environment variables in your code that is written in **Python**, use the `environ.get` function in the `os` module (e.g. `os.environ.get("key")`)
- For **Node.js**, use `process.env` (e.g. `process.env.key`), and for **Java** use `System.getenv()` (e.g. `System.getenv("key")`).

### **10.3 Using secrets in Cloud Run**

- Your service or job might need to access downstream services that require **sensitive configuration** such as **API keys**, **passwords**, or other information.
- For **Cloud Run services**, it’s recommended to store this type of sensitive information in a **secret** that is created in [**Secret Manager**](https://docs.cloud.google.com/secret-manager/docs/overview?hl=en).
- Secret Manager is a **Google Cloud service** that lets you **store**, **manage**, and **access secrets**.
- A **secret** is an **object** that contains a **collection of metadata** like r**eplication locations**, **labels**, **permissions**, and other information; and **secret versions**.
- A **secret version stores** the **actual secret data** such as an API key or password as a text string or binary blob.

You can make a **secret accessible** to your service or job running in **Cloud Run** in either of two ways:
- **Mount** the **secret** as a **volume**, which makes the secret **available to the container as a file**. Reading a volume always **fetches the secret value from Secret Manager**, so it can be used with the latest version.
- **Pass a secret** to your Cloud Run service as an **environment variable**. Environment variables are **resolved at instance startup time**, so if you use this method, it’s recommended that you pin the secret to a particular version rather than using latest.

**Any configuration change** such as **updating secrets** leads to the creation of a **new service revision**. Subsequent revisions will also automatically get this configuration setting.


```bash
# secret mounted as a volume
gcloud run deploy my-service --image \
my-container-image --update-secrets= \
SECRET_FILE_PATH=my_secret:VERSION

# secret passed as an environment variable
gcloud run deploy my-service --image \
my-container-image --update-secrets= \
ENV_VAR_NAME=my_secret:VERSION
```

To allow a Cloud Run service to access a secret, you must grant the **Secret Manager Secret Accessor role** to the **Cloud Run service account**.

```bash
cloud secrets add-iam-policy-binding my-secret-id \
–-member="my-service-account-email" –-role="roles/secretmanager.secretAccessor"
```

### Summary:
- Environment variables are set as key-value pairs and injected into your application container to make them accessible to your service or job.
- The default value of an environment variable set in the container’s Dockerfile can be overridden when a service is deployed.
- Use secrets to store and access sensitive information in a Cloud Run service or job.
- To access a secret, mount it as a volume or provide it as an environment variable for the service or job.

---

## **11. Development and testing**

In this section, we discuss how you can **develop** and **test your applications locally** before deploying them to Cloud Run.

### **11.1 Is your application a good fit for Cloud Run?**

In order to be a **good fit for Cloud Run**, your **application** needs to meet all of the following **criteria**. Your application:

- **Serves requests**, **streams**, or **events** delivered over **HTTP**, **HTTP/2**, **WebSockets**, or **gRPC**, or **executes to completion**.
- Does **not** require a local persistent file system, but either a **local ephemeral file system** or a **network file system**.
- Is built to **handle multiple instances** of the **app running simultaneously**.
- Does **not** require more than **8 CPU** and **32 GiB** of memory per instance.
- Meets **one of the following criteria**:
    - Is **containerized**.
    - Is written in [**Go, Java, Node.js, Python, or .NET**](https://docs.cloud.google.com/run/docs/deploying-source-code?hl=en#supported).
    - You **can** otherwise **containerize it**.

If your app meets those criteria, then it’s a good fit for Cloud Run!

```mermaid
flowchart LR
    %% Left Side: Use Cases / Triggers
    subgraph Sources["Cloud Run Use cases"]
        direction TB
        Web["✓ WEBSITE<br/>(Web Browser)"]
        API["✓ REST API BACKEND<br/>(Mobile App)"]
        Data["✓ DATA PROCESSING<br/>✓ SCHEDULED WORKFLOW<br/>(Cloud Storage)"]
    end

    %% Middle: Messaging & Compute
    PubSub["Pub/Sub"]
    CloudRun(("Cloud Run"))

    %% Right Side: Storage & Analytics
    subgraph Destinations[" "]
        direction TB
        CloudSQL["Cloud SQL"]
        Firestore["Firestore"]
        BigQuery["BigQuery"]
    end

    %% Connections
    Web --> CloudRun
    API --> CloudRun
    Data -->|"NEW FILE"| PubSub
    PubSub -->|"PUSH"| CloudRun

    CloudRun --> CloudSQL
    CloudRun --> Firestore
    CloudRun -->|"STORE DATA"| BigQuery

    %% Styling
    classDef containerStyle fill:#f8f9fa,stroke:#202124,stroke-width:2px,color:#202124;
    classDef invisibleBox fill:none,stroke:none;
    classDef nodeStyle fill:#ffffff,stroke:#202124,stroke-width:2px,color:#202124;
    classDef crStyle fill:#e8f0fe,stroke:#1a73e8,stroke-width:2px,color:#202124;
    classDef gcpStyle fill:#e1f0ff,stroke:#4285f4,stroke-width:2px,color:#202124;

    class Sources containerStyle;
    class Destinations invisibleBox;
    class Web,API,Data nodeStyle;
    class CloudRun crStyle;
    class PubSub,CloudSQL,Firestore,BigQuery gcpStyle;
```

*This diagram illustrates **common Cloud Run use cases**—including **serving websites**, **REST API backends**, and **event-driven data processing** or **scheduled workflows** (triggered via **Cloud Storage** and **Pub/Sub push**)—that connect to **downstream data stores** like Cloud SQL, Firestore, and BigQuery*

### **11.2 Cloud Run developer workflow**

- You can write **code** in **any programming language** and deploy it on Cloud Run if you can build a **container image** from it.

```mermaid
flowchart LR
    %% Step 1: Write your code
    subgraph Step1["1. Write your code"]
        direction TB
        SC["Source code<br/>&lt;/&gt;"]
    end

    %% Build Icon
    Build(("🔧"))

    %% Step 2: Build and package
    subgraph Step2["2. Build and package"]
        direction TB
        subgraph Img["Container image"]
            App(["Application"])
        end
    end

    %% Step 3: Deploy to Cloud Run
    subgraph Step3["3. Deploy to Cloud Run"]
        direction TB
        WebApp["Web application"]
    end

    %% Connections
    SC --> Build
    Build --> Img
    Img --> WebApp

    %% Styling to match the image
    classDef stepBox fill:none,stroke:none,color:#ffffff,font-weight:bold;
    classDef grayBox fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef scStyle fill:#f1f3f4,stroke:#e37400,stroke-width:2px,color:#e37400;
    classDef buildStyle fill:#e37400,stroke:#c26401,color:#ffffff;
    classDef appStyle fill:#1a73e8,stroke:#1557b0,color:#ffffff;
    classDef webStyle fill:#f1f3f4,stroke:#9aa0a6,color:#202124;

    class Step1,Step2,Step3 stepBox;
    class Img grayBox;
    class SC scStyle;
    class Build buildStyle;
    class App appStyle;
    class WebApp webStyle;
```

*This diagram illustrates the **three-step Cloud Run developer workflow**: **writing source code**, **building and packaging** it into a **container image**, and **deploying it as a web application** to Cloud Run.*



- **Building container images** is **optional**. If you use **Go, Node.js, Python, Java, .NET Core, or Ruby**, you can use the **source-based deployment option** that **builds the container for you** and deploys it on Cloud Run.
- If you use the **source-based approach**, you **deploy your source code**, instead of a container image. Using **Buildpacks**, Cloud Run then builds your source, and packages the application along with its dependencies into a container image for you. Buildpacks is discussed in the course on Developing Containerized Applications on Google Cloud.
- **Buildpacks** (specifically Google Cloud Buildpacks, based on the open-source Cloud Native Buildpacks standard) are the **tool/engine** that automatically **converts** your raw **source code** into a **runnable container image**, **without** requiring you to write a **Dockerfile**.

```mermaid
flowchart LR
    %% Step 1: Write your code
    subgraph Step1["1. Write your code"]
        direction TB
        SC["Source code<br/>&lt;/&gt;"]
    end

    %% Step 2: Deploy to Cloud Run
    subgraph Step2["2. Deploy to Cloud Run"]
        direction LR
        BP["Buildpacks<br/>🤖"]
        Img["Container image"]
        WebApp["Web application"]

        BP --> Img
        Img --> WebApp
    end

    %% Connection from Step 1 to Step 2
    SC --> BP

    %% Styling to match the image
    classDef step1Box fill:none,stroke:none,color:#ffffff,font-weight:bold;
    classDef step2Box fill:none,stroke:#1a73e8,stroke-width:2px,color:#ffffff,font-weight:bold;
    classDef scStyle fill:#f1f3f4,stroke:#e37400,stroke-width:2px,color:#e37400;
    classDef bpStyle fill:#ffffff,stroke:#5f6368,stroke-width:1.5px,color:#202124;
    classDef grayBox fill:#f1f3f4,stroke:#dadce0,color:#202124;
    classDef webStyle fill:#f1f3f4,stroke:#9aa0a6,color:#202124;

    class Step1 step1Box;
    class Step2 step2Box;
    class SC scStyle;
    class BP bpStyle;
    class Img grayBox;
    class WebApp webStyle;
```
### **11.3 Application on Cloud Run must handle web requests**

- Cloud Run supports **secure HTTPS requests** to your application
- On Cloud Run, your application can either run **continuously** as a service or as a job. Cloud Run **services** respond to **web requests** or **events**, while **jobs** perform work and **quit** when that work is completed.
- Cloud Run:
    - Provisions a valid **TLS certificate** and other configuration to support HTTPS requests
    - **Handles incoming requests**, **decrypts** and **forwards them** to your application

- Cloud Run expects your **container** to **listen on port 8080** to **handle web requests**. The port number is a **configurable default**, so if it is unavailable for your application, you can change the application's configuration to use a different port
- You don't need to provide an HTTPS server, Google's infrastructure handles that for you, providing the HTTP server and a reverse proxy that manage certificate renewals, handles the TLS handshake using a valid certificate it automatically provisioned, decrypts the request, and forwards the plain HTTP request to your container (on port 8080 by default). 

- **TLS** (**Transport Layer Security**) is a **cryptographic protocol** that **encrypts data sent over a network** and **verifies** the **identity** of the **server** you're **connecting** to. It's the modern successor to SSL (Secure Sockets Layer) and is what puts the "S" in HTTPS. It does three main things for a web connection:
    - **Encryption**: Scrambles traffic between the client (like a browser) and the server so anyone intercepting it on the network can't read it.
    - **Authentication**: Uses a **TLS certificate** (issued by a trusted Certificate Authority) to prove the server really is who it claims to be (e.g., your.domain or ***.run.app).
    - **Integrity**: Ensures the data hasn't been tampered with or corrupted in transit.

```mermaid
flowchart LR
    Client((Client))
    URL["https://***.run.app<br/>https://your.domain"]

    subgraph CloudRun["Cloud Run service"]
        Endpoint(( ))
        Container[Container]
    end

    Client -- "HTTPS<br/>Web requests and events" --> Endpoint
    URL -.-> Endpoint
    Endpoint --> Container

    classDef clientStyle fill:#188038,stroke:#188038,color:#fff
    classDef containerStyle fill:#1a73e8,stroke:#1a73e8,color:#fff
    classDef serviceStyle fill:#f1f3f4,stroke:#dadce0,color:#202124
    classDef endpointStyle fill:#80868b,stroke:#80868b,width:10px,height:10px
    classDef urlStyle fill:none,stroke:none,color:#fff,text-align:left

    class Client clientStyle
    class Container containerStyle
    class CloudRun serviceStyle
    class Endpoint endpointStyle
    class URL urlStyle
    linkStyle 1 stroke:#f29900,stroke-width:2px,stroke-dasharray:5 5
```

*Cloud Run handles **TLS termination** at **its managed endpoint** (`*.run.app `or a custom domain), **decrypting incoming HTTPS requests** and **events** before forwarding them to your container (port 8080 by default).*

### **11.4 Container runtime contract**

[Container runtime contract](https://docs.cloud.google.com/run/docs/container-contract?hl=en)

Key **requirements** for **running containers** in Cloud Run:

- Your **application** can be written in **any programming language** and must be **containerized** using **any base image**. **Executables** in the **container image** must be **compiled** for **Linux 64-bit**.
    - Cloud Run accepts container images in the Docker Image Manifest V2, Schema 1, Schema 2, and OCI image formats.
- When running as a **Cloud Run service**, your container must **listen** for **requests** on the **correct port**. Your container instance must **send a response within** the time specified in the **request timeout setting** (max. 1 hour) after it receives a request, including the container instance startup time. Otherwise, the request is ended and a 504 error is returned.
- For **Cloud Run jobs**, the **container** must exit with **exit code 0** when the job has **successfully completed**, and exit with a **non-zero exit code** when the **job has failed**.
    - Because jobs should not serve requests, the container should not listen on a port or start a web server.
- The container should **not implement any transport layer security** directly because **TLS is terminated by Cloud Run** for **HTTPS** and **gRPC**. Requests are then proxied as HTTP/1 or gRPC to the container. For HTTP/2, your container must handle requests in HTTP/2 cleartext format.

### **11.5 Cloud Run execution environments**

Cloud Run has **two execution environments** that run your services and jobs: First generation, and second generation.

| **First generation** | **Second generation** |
| :--- | :--- |
| Used for **services** by **default**, and can be changed. | Used for **jobs** by default, and cannot be changed. |
| Use with **services** that must **scale out quickly**. | Use when a **network file system** is required. |
| Use with **services** that need **short cold start times**. | Use with **services** with **steady traffic**, and tolerant with slower cold starts. |
| Use with **services** with **infrequent traffic**. | Use when **CPU-intensive workloads** are required. |
| Use with **services** that **consume less than 512MiB of memory**. | Use when unimplemented system calls cause issues in first generation environments. |

- **Cloud Run services** by default operate within the **first generation execution environment**, which features **shorter cold start times** and **emulation of most**, but not all **operating system calls**. The **second generation execution environment** provides **full Linux compatibility** rather than system call emulation. 
- You can **change the execution environment** for **services** only. Cloud Run **jobs** automatically use the **second generation execution environment**, which cannot be changed for jobs. You can choose between the two environments based on the needs of your Cloud Run service.

- The **second generation** execution environment provides:
    - **Faster CPU** performance
    - **Faster network** performance, especially in the presence of packet loss
    - **Full Linux compatibility**, including support for all system calls, namespaces, and cgroups
    - **Network file system** support

- A **network file system** (often shortened to **NFS**) is a system that lets a computer access and modify **files stored on a remote server over a network**, making those files look and behave just like they are saved on a local hard drive.
    - **Containers** like those in Cloud Run are **ephemeral**: when a container scales down or restarts, anything saved to its local disk disappears. Also, if you have 10 **instances** of a **service running at once**, each instance has its own **isolated local disk** and can't see what the others wrote.
    - A **network file system** (like [**Google Cloud Filestore**](https://docs.cloud.google.com/run/docs/configuring/services/nfs-volume-mounts), which uses the NFS protocol) solves this by providing a **single shared drive** that all your Cloud Run instances can connect to at the same time.
    - The **Cloud Run second generation execution environment** is required for this because it provides the **full Linux kernel capabilities** needed to **mount a network file system**, something the more lightweight first generation doesn't support.

### **11.6 File system and data storage access**

- On Cloud Run, your **container** has **access** to a **writable in-memory filesystem**. Writing to a file from your container uses your container instance’s allocated memory.
- Data written to the file system does **not persist** when the container instance is stopped. You can use the **in-memory file system** as a **cache**, to **store disposable per-request data**, or **configuration**.
- If you need to **persist data** beyond a container instance lifetime, and you want to use standard file system semantics, you can use [**Filestore**](https://docs.cloud.google.com/run/docs/configuring/services/nfs-volume-mounts?hl=en) or other **self-managed network file systems** with Cloud Run. 
- To use network file systems with Cloud Run, you must specify the *[*second generation execution environment**](https://docs.cloud.google.com/run/docs/configuring/execution-environments?hl=en) when you deploy your service to Cloud Run.
- For more details on setting up a network file system for Cloud Run, refer to the [documentation](https://docs.cloud.google.com/run/docs/configuring/jobs/nfs-volume-mounts?hl=en).
- To **access Cloud Storage** as a **mounted network file system** onto a Cloud Run service, you can use **[Cloud Storage FUSE]**(https://docs.cloud.google.com/run/docs/configuring/services/cloud-storage-volume-mounts?hl=en).
- If you don't need a standard file system, the simplest option is to use [**cloud data storage client libraries**](https://docs.cloud.google.com/run/docs/integrate/using-gcp-services?hl=en#data). With these libraries, you can connect your Cloud Run service to **Firestore**, **Cloud SQL**, **Spanner**, **Cloud Storage**, **Memorystore**, and **BigQuery storage** services on Google Cloud.

```mermaid
flowchart LR
    subgraph Container["Container"]
        direction TB
        CL["Client library"]
        AC["Application code"]
        IMFS["In-memory file system"]
        
        AC -- "ephemeral" --> IMFS
    end

    subgraph CloudStorage["Cloud data storage"]
        direction TB
        GCS["Cloud Storage"]
        MS["Memorystore"]
        SQL["Cloud SQL"]
        FS["Filestore"]
        FST["Firestore"]
        BQ["BigQuery"]
        SP["Spanner"]
    end

    Container -- "persistent" --> CloudStorage

    %% Styling to match the image
    style Container fill:#f1f3f4,stroke:#5f6368,stroke-width:1px
    style CloudStorage fill:#e8f0fe,stroke:#000000,stroke-width:1.5px
    style CL fill:#e37400,stroke:none,color:#ffffff
    style AC fill:#e37400,stroke:none,color:#ffffff
    style IMFS fill:#aecbfa,stroke:#1967d2,stroke-width:1px,color:#000000
    
    classDef gcpService fill:#d2e3fc,stroke:#4285f4,stroke-width:1px,color:#174ea6
    class GCS,MS,SQL,FS,FST,BQ,SP gcpService
```

### **11.7 Cloud Code**

- **Cloud Code** is a **set of plugins** for popular **IDEs** that make it **easier** to **create**, **deploy**, and **integrate** your **applications** with Google Cloud.
    - Plugins for VSCode, IntelliJ and Cloud Shell
- Cloud Code provides **IDE support** for the **full development cycle** of **Kubernetes** and **Cloud Run applications**, from creating and customizing a new application from sample templates to running your finished application. 
- Cloud Code provides **samples**, **configuration snippets**, and a **tailored debugging experience** — making developing with Kubernetes and Cloud Run a whole lot easier.
- While Cloud Code works with any cloud platform, it provides a streamlined experience for easy creation of clusters hosted on Google Cloud and better integration with Google Cloud tools like Cloud Source Repositories, Cloud Storage, and Cloud Client Libraries
- It supports **log streaming** and **viewing**

- [Install the Cloud Code for VS Code extension](https://docs.cloud.google.com/code/docs/vscode/install?hl=en)
- [Extending Cloud Code with custom templates](https://cloud.google.com/blog/products/serverless/extending-cloud-code-with-custom-templates)

### **11.8 Local testing**

During **development**, you can **run** and **test** your **container locally**, prior to deploying it to Cloud Run. To run and test locally, you can use Cloud Code or Docker that you can install on your machine.

- The **Cloud Code plugin** for supported IDEs lets you **locally
run** and **debug** your **container image** in a **Cloud Run emulator** within your **IDE**. The emulator lets you **configure** an **environment** that is **representative** of your **service** running on Cloud Run.
    - You can **configure properties** like CPU and memory allocation, specify **environment variables**, and set Cloud SQL database **connections** in Cloud Code.

- **gcloud CLI** contains a **local development environment** for **emulating Cloud Run** that can **build a container** from **source**, **run** the container on your **local machine**, and automatically rebuild the container upon source code changes. 
    - If a `Dockerfile` is present in the local directory, it’s used to build the container. 
    - If **no** `Dockerfile` is present, the container is built with **Google Cloud's buildpacks**. 
    - To test your service locally, visit http://localhost:8080/ in your browser.

- To test your container image locally using **Docker**, use the `docker run command`, providing the container image URL, and the port that your application will listen on for HTTP(S) requests. To test your service locally, visit http://localhost:port/ in your browser.

### Summary:
- Use Cloud Run to run containerized applications that are written in any
programming language.
- With the source-based approach, build your source code with Buildpacks and deploy to Cloud Run.
- As a service running on Cloud Run, your container must listen for requests on
the configured port, and return a response within a specified time.
- Use Cloud Code with popular IDEs to easily create, deploy, and integrate your
applications with Google Cloud.
- Test your application locally with Cloud Code, the gcloud CLI, or with Docker
before deploying to Cloud Run.

---

## **12. Managing service deployments and revisions**

### **12.1 Building containers**

| **Docker** | **Cloud Build** | **Cloud Run** |
| :--- | :--- | :--- |
| Build a **container image** **locally** with a `Dockerfile`. | Build a **container image** on **Google Cloud**. | Uses **buildpacks** or a `Dockerfile` to build a **container from source code**. |
| **Push** the container image to a **repository**. | Use a `Dockerfile` or Google Cloud's **buildpacks**. | Deploys a **container** to **Cloud Run**. |

- Before we discuss Cloud Run deployment, let’s talk about how you can build your
containerized application.
- We discussed how you can build containers with Docker and other CI/CD tools such as Cloud Build in the course on Deploying Containerized Applications on Google Cloud.
- To build your application into a container image with Docker or with Cloud Build, you can use a `Dockerfile`. To build a container locally, you can install Docker and use the `docker build` command to **build** your **container image**. To **push** the **local container image** to an **image repository**, use the `docker push` command.
- To build your container image from **source code** *without* creating a `Dockerfile`, you can use **Buildpacks**. Google provides a set of[CNCF-compatible Buildpacks](https://docs.cloud.google.com/docs/buildpacks/overview?hl=en) that build source code into container images designed to run on Google Cloud container platforms, including Cloud Run. To **build a container image** with Google Cloud’s buildpacks using **Cloud Build**, run the `gcloud builds submit` command with the `pack` flag.
- **Buildpacks** are built into Cloud Run to enable a **source-based deployment workflow**. The `gcloud run deploy` command with the `source` flag **builds your application source code** with a `Dockerfile` (if one is present), or with **Google Cloud’s buildpacks**. The **resulting container image** is also **uploaded** to an **image repository** and deployed to Cloud Run.
- You can also **build** your **container image locally** with **Google Cloud’s buildpacks** using the `pack` command

### **12.2 Deploying containers to Cloud Run**

- Before a container is deployed to Cloud Run, the **container image** must be **stored** in a **repository** that **Cloud Run can access**.
- You can use container images that are stored in **Artifact Registry** or **Docker Hub**. You can also use container images from other public or private registries (like JFrog Artifactory, Nexus, or GitHub Container Registry), by setting up an Artifact Registry remote repository. Google recommends the use of Artifact Registry.
- You can use **container images** that are **stored** in the **same project** as the one you are creating the job or service in, or f**rom other Google Cloud projects**, if the correct IAM permissions are set. To view more details on how to set these permissions, view the [documentation](https://docs.cloud.google.com/run/docs/deploying?hl=en#other-projects).
- If you usually host your container images somewhere else such as an **unsupported public or private container registry**, remember that with Cloud Run you’ll need to push them to Artifact Registry first. You can achieve this with the `docker push` command.

```mermaid
flowchart LR
    Dev(("Developer")) -- "Push image" --> AR["Artifact Registry"]
    
    subgraph CloudRunBox[" "]
        CR["Cloud Run"]
    end
    
    AR -- "Pull image" --> CloudRunBox

    %% Styling to match the image
    style Dev fill:#34a853,stroke:none,color:#ffffff
    style AR fill:#dadce0,stroke:none,color:#202124
    style CloudRunBox fill:#dadce0,stroke:none
    style CR fill:#ffffff,stroke:none,color:#202124
    linkStyle default stroke:#1a73e8,stroke-width:1.5px
```

### **12.3 Deploying containers to Cloud Run: Artifact Registry**

- **Artifact Registry** is a **universal package manager service** in Google Cloud that is used to **store** and **manage software artifacts** in **private repositories**, including c**ontainer images**, and **software packages**.
- It’s the recommended container registry for Google Cloud.
- Artifact Registry **integrates with Cloud Build** to store the packages and container images from your builds.
- To host your container images, you create a “Docker repository” that Cloud Run can pull container images from. 

### **12.4 Pushing container images to Artifact Registry**

- When you’re ready to deploy your container image to Cloud Run, you begin by
**“pushing”** (that’s a term used for uploading) the **image** to a **Docker repository** in **Artifact Registry**.
- Your **container image** will have a **unique URL** in the repository, for example, us-central1-docker.pkg.dev/${PROJECT_ID}/my-repo/my-image, which you can use when you deploy the image to Cloud Run. 

```mermaid
flowchart LR
    Dev(("Developer"))

    subgraph ImageBox["Container image"]
        App(["Application"])
    end

    subgraph AR["Artifact Registry"]
        subgraph Repo["Docker repository"]
            direction LR
            Slot1[" "]
            Slot2[" "]
            Slot3[" "]
        end
    end

    Note["Every container has a unique <b>image URL</b>."]

    Dev -- "Push image" --> ImageBox
    ImageBox --> Repo
    Note -.-> Slot1

    %% Styling to match the image
    style Dev fill:#34a853,stroke:none,color:#ffffff
    style ImageBox fill:#e37400,stroke:none,color:#ffffff
    style App fill:#1a73e8,stroke:none,color:#ffffff
    style AR fill:#f1f3f4,stroke:none,color:#202124
    style Repo fill:#dadce0,stroke:none,color:#202124
    style Slot1 fill:#dadce0,stroke:#5f6368,stroke-width:1.5px
    style Slot2 fill:#e37400,stroke:none
    style Slot3 fill:#e37400,stroke:none
    style Note fill:transparent,stroke:none,color:#ffffff

    linkStyle 0,1 stroke:#1a73e8,stroke-width:1.5px
    linkStyle 2 stroke:#e37400,stroke-width:1.5px,stroke-dasharray: 5 5
```

### **12.5 Pulling container images from Artifact Registry**

- After your container image has been pushed into the Docker repository, you can
deploy it to a service on Cloud Run.
- This means you **hand the container image URL** to **Cloud Run**, which then **pulls** the i**mage from Artifact Registry**.
- To ensure that containers on Cloud Run start reliably and quickly, **Cloud Run copies and stores the container image locally**. The internal container storage is fast, which ensures that your image size does not impact your container startup time. Large images load as quickly as small ones.
- Because Cloud Run copies the image, it won’t be an issue if you accidentally delete a deployed container image from Artifact Registry. The copy ensures that your Cloud Run service will continue to work

```mermaid
flowchart LR
    subgraph CR["Cloud Run"]
        subgraph Service["Service"]
            CI(["Container image"])
        end
    end

    subgraph AR["Artifact Registry"]
        subgraph Repo["Docker repository"]
            direction LR
            Slot1[" "]
            Slot2[" "]
            Slot3[" "]
        end
    end

    Slot3 -- "Cloud Run pulls and copies the container image." --> Service

    %% Styling to match the image
    style CR fill:#f1f3f4,stroke:none,color:#202124
    style Service fill:#dadce0,stroke:none,color:#202124
    style CI fill:#e37400,stroke:none,color:#ffffff
    style AR fill:#f1f3f4,stroke:none,color:#202124
    style Repo fill:#dadce0,stroke:none,color:#202124
    style Slot1 fill:#4285f4,stroke:none
    style Slot2 fill:#4285f4,stroke:none
    style Slot3 fill:#e37400,stroke:none

    linkStyle 0 stroke:#1a73e8,stroke-width:1.5px
```

### **12.6 Create or update a Cloud Run service**

- To deploy a container image to Cloud Run, use the Google Cloud console or gcloud CLI to create or update an existing service, and provide the container image URL.
- When you **deploy a container image** for the **first time**, Cloud Run creates a **service** and its **first revision**. 
- There is only **one container image per service**.
- To be able to deploy, you must have one of Owner, Editor, or both the **Cloud Run Admin** and **Service Account** user roles. You can also have a custom role that includes the necessary permissions.

```mermaid
flowchart LR
    Dev(("Developer<br/><sub>gcloud run deploy --image=...</sub>"))
    SC["Service<br/>configuration"]

    subgraph CR["Cloud Run"]
        subgraph Service["Service"]
            Rev(["Revision"])
        end
    end

    subgraph AR["Artifact Registry"]
        subgraph Repo["Docker repository"]
            direction LR
            Img1[" "]
            Img2[" "]
            Img3[" "]
        end
    end

    Dev -- "Create/Update service" --> SC
    SC --> Rev
    SC -- "References image URL" --> Img1

    %% Styling to match the image
    style Dev fill:#34a853,stroke:none,color:#ffffff
    style SC fill:#1a73e8,stroke:none,color:#ffffff
    style CR fill:#f1f3f4,stroke:none,color:#202124
    style Service fill:#dadce0,stroke:none,color:#202124
    style Rev fill:#ffffff,stroke:none,color:#202124
    style AR fill:#f1f3f4,stroke:none,color:#202124
    style Repo fill:#dadce0,stroke:none,color:#202124
    style Img1 fill:#e37400,stroke:none
    style Img2 fill:#e37400,stroke:none
    style Img3 fill:#e37400,stroke:none

    linkStyle 0,1 stroke:#1a73e8,stroke-width:1.5px
    linkStyle 2 stroke:#e37400,stroke-width:1.5px
```

### **12.7 Deploying a new service revision**

Each **revision** of a Cloud Run service is **immutable**. To update your application on Cloud Run, you generally follow these steps:

1. Modify your application source code.
2. Build and package your application into a container image.
3. Push the container image to Artifact Registry.
4. Redeploy the container image to the Cloud Run service.

- When you **re-deploy your container image** to an **existing service**, a **new revision** is **automatically created.**
- You can deploy a new revision using the Google Cloud console, the gcloud CLI, a
YAML configuration file, or with Terraform.

### **12.8 Service configuration**

- **Changing** any **configuration settings** of your Cloud Run service results in the creation of a **new revision**, even if there is no change to the container image itself:
    - Container image URL
    - Container entrypoint and arguments
    - Secrets and environment variables
    - Request timeout
    - Concurrency
    - CPU/timeout limits
    - Scaling boundaries
    - GCP configuration (service accounts, connectors)
- Subsequent service revisions will also automatically get these configuration settings unless you make explicit updates to change them.

### **12.9 Updating a service**

- The **service resource** includes **configuration** that describes **how Cloud Run runs your application**.
- After you make **changes** to your **application** or its **service configuration**, and **deploy** it, Cloud Run creates a **new revision** of your service.
- You can **control** sending all **traffic** to the new revision immediately when the new revision is healthy.
- You can also perform a **gradual rollout** by controlling the percentage of requests sent to the new revision.

```mermaid
flowchart LR
    You(("You"))
    SR["Service<br/>resource"]
    CR(("Cloud Run"))
    Webapp["Your webapp"]
    Config["<b>Configuration:</b><br/>Container image URL,<br/>environment variables,<br/>CPU/memory size,<br/>scaling boundaries"]

    You -- "Deploy or<br/>change<br/>configuration" --> SR
    Config --> SR
    SR -- "Watch<br/>changes" --> CR
    CR -- "Deploy<br/>new revision" --> Webapp
    SR -- "The service configuration<br/>describes how <b>Cloud Run</b><br/>runs your application." --> Webapp

    %% Styling to match the image
    style You fill:#34a853,stroke:none,color:#ffffff
    style SR fill:#d2e3fc,stroke:#1a73e8,stroke-width:1px,color:#202124
    style CR fill:#f1f3f4,stroke:#dadce0,stroke-width:1px,color:#202124
    style Webapp fill:#ffffff,stroke:#9aa0a6,stroke-width:1.5px,color:#202124
    style Config fill:transparent,stroke:none,color:#ffffff

    linkStyle 0,1,2,3 stroke:#80868b,stroke-width:1.5px
    linkStyle 4 stroke:#e37400,stroke-width:1.5px
```

### **12.10 A service revision is immutable**

- Cloud Run deploys your application after every change that you make to the service resource.
- At the same time, it also makes an **immutable copy** of the **service resource**, called a **revision**. “Immutable” means that you can’t make changes to a revision.
- You can only **add new revisions** to make **further updates**.
- A revision is an **immutable copy** of your **container image** and **service configuration**.

```mermaid
flowchart LR
    SR["Service<br/>resource"]
    CR(("Cloud Run"))
    Rev["Revision"]
    Older["Older<br/>revisions"]

    subgraph RevDetails["Revision"]
        direction TB
        CI["Container<br/>image"]
        Plus(("+"))
        SC["Service<br/>Configuration"]
        CI --- Plus --- SC
    end

    SR -- "Watch<br/>changes" --> CR
    CR -- "Makes an<br/>immutable copy" --> Rev
    Rev -.-> RevDetails
    Rev --> Older

    %% Styling to match the image
    style SR fill:#d2e3fc,stroke:#1a73e8,stroke-width:1px,color:#202124
    style CR fill:#f1f3f4,stroke:#dadce0,stroke-width:1px,color:#202124
    style Rev fill:#f1f3f4,stroke:#9aa0a6,stroke-width:1px,color:#202124
    style Older fill:transparent,stroke:none,color:#ffffff
    style RevDetails fill:#f1f3f4,stroke:none,color:#202124
    style CI fill:#d2e3fc,stroke:none,color:#202124
    style Plus fill:#137333,stroke:none,color:#ffffff
    style SC fill:#ffffff,stroke:none,color:#202124

    linkStyle 0,1,3 stroke:#ffffff,stroke-width:1.5px
    linkStyle 2 stroke:#ffffff,stroke-width:1.5px,stroke-dasharray: 5 5
    linkStyle 4,5 stroke:#ffffff
```

### **12.11 Serving traffic**

- After a **new service revision** is created, **Cloud Run** will first **scale up the new revision** to **match** the **capacity of the current revision**.
- Cloud Run **waits for the container instances** in that revision to **finish starting up**.
- While this is happening, the container instances in the current revision still serves any request traffic to the service.
- Once the container instances in the new service revision are ready, Cloud Run routes traffic to the new revision.
- Both revisions (the “previous” revision and the “new” revision) autoscale
independently. The containers in the previously active revision will eventually stop serving requests and become idle.
- The new revision might have to add more containers to handle demand, and the
previous revision will eventually remove the idle containers and scale to zero.
- As mentioned previously, you can **gradually migrate traffic to the new revision** by **setting the percentage of requests** sent to the new revision.
- To perform a **gradual rollout of changes to an application**, a **new service revision** can be **configured** to **receive no traffic initially**, when deployed with the `–no-traffic` option. 
- To gradually increase the amount of traffic received by the new service revision, you can then update the service to specify an incremental percentage value.

### **12.12 Pinning traffic**

- You can also **pin request traffic** to a **specific service revision** rather than the latest revision, decoupling the deployment of a new revision from the migration of traffic.
- This also means that if you add a new revision, Cloud Run will not automatically send traffic to that new revision.
- Pinning to a revision is useful if you want to roll back to previous revision, or if you first want to test your new revision before migrating all request traffic to it.
- This is achieved by **setting the percentage of request traffic** to the **revision** to **100**.
- You can set this in the Google Cloud console, with the gcloud CLI, a YAML
configuration file, or with Terraform.

### **12.13 Tagging service revision**

- When you **deploy a service**, you can **assign a tag to the new revision** that lets you **access the revision at a specific URL** without serving traffic.
- You can then use that tag to gradually migrate traffic to the tagged revision, or to rollback a tagged revision.
- A common use case for this feature is to use it for **testing** and **vetting** of a **new service revision** before it serves any traffic.
- A **tagged revision** has its **own unique URL**, which is the **URL of the Cloud Run service** and the **name of the tag added as a prefix**. For example, if you used the tag name green on the service hello, you would test the tagged revision at the URL: `https://green---hello-xyz-uc.a.run.app`.
- For example, you might want to tag a revision with the ID of the commit in version control that was used to create the revision.
- After confirming that the new revision works properly, you can start migrating traffic to it using the Google Cloud console, the gcloud command line, Terraform, or a YAML file.

### **12.14 Splitting traffic**

- **Cloud Run** lets you specify **which service revisions** should **receive traffic**, and to specify traffic percentages that are received by a revision.
- This feature lets you **roll back to a previous revision**, gradually roll out a revision, and **split traffic** between multiple revisions.
- To split request traffic between multiple service revisions, you specify a percentage value. This value indicates the percentage of requests that are routed to each revision. You can configure this percentage in the Google Cloud console, with the gcloud CLI, a YAML configuration file, or with Terraform.
- Traffic routing adjustments are not instantaneous. When you change traffic splitting configuration for revisions, all requests currently being processed will continue to completion. In flight requests will not be dropped and may be directed to either a new revision or a previous revision during the transition period.
- By default, requests from the same client can be handled by different container
instances in a service revision. To change this behavior, you can enable session
affinity for a revision in Cloud Run. Session affinity is a best effort made by Cloud Run to route requests from the same client to the same revision container instance.
- If you are splitting traffic between multiple revisions with session affinity enabled, see session affinity and traffic splitting for details on the effect of session affinity on traffic splitting.

### Summary:
-  When deploying to Cloud Run, you can use container images that are stored
in Artifact Registry, or Docker Hub. You can also use container images from
other public or private registries by setting up an Artifact Registry remote
repository. Google recommends the use of Artifact Registry.
- To ensure that containers on Cloud Run start reliably and quickly, Cloud Run
copies and stores the container image locally.
- When you deploy a container image for the first time, Cloud Run creates a
service and its first revision. There is only one container image per service.
- Changing any configuration settings of your Cloud Run service results in the
creation of a new revision.
- Cloud Run lets you split traffic between service revisions based on the
percentage of requests received by the service.

---


## **13. Integrating with GCP services**

### **13.1 Connect to GCP services**

- You can use Cloud Run to **connect to supported Google Cloud services** from your **application** using the **client libraries** that those services provide. - The client libraries use the **built-in service account** to **transparently authenticate** with Google Cloud services. This service account that has the **Project > Editor role**, which means it’s able to call all Google Cloud APIs and have read and write access on all resources in your Google Cloud project.
- As mentioned previously, you should use a **per-service identity** to **restrict the APIs and resources** that your Cloud Run service can access. You can do this by **assigning a service account** with a **minimal set of permissions** to your Cloud Run service. 
- For example, if your Cloud Run service is only reading data from Firestore, you should assign it a service account that only has the Firestore User IAM role.
- For a full list of Google Cloud services with which you can integrate your Cloud Run service, refer to the [documentation](https://docs.cloud.google.com/run/docs/integrate/using-gcp-services?hl=en#recommended-services).

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'lineColor': '#fbbc04',
    'textColor': '#202124',
    'edgeLabelBackground': '#f8f9fa'
  }
}}%%
flowchart LR
    subgraph CR["Cloud Run"]
        subgraph Service["Service"]
            subgraph Container["Container"]
                direction TB
                CL["Client library"]
                AC["Application code"]
            end
        end
    end

    subgraph GCP["Google Cloud"]
        direction TB
        PS["Pub/Sub"]
        FS["Firestore"]
        MS["Memorystore"]
        PS ~~~ FS ~~~ MS
    end

    CL -- "<b>API call</b><br/>🔑 Access/ID token" --> GCP

    %% Styling: High-contrast light/colored backgrounds for dark mode compatibility
    style CR fill:#f1f3f4,stroke:#dadce0,color:#202124
    style Service fill:#dadce0,stroke:#bdc1c6,color:#202124
    style Container fill:#e37400,stroke:none,color:#ffffff
    style CL fill:#137333,stroke:none,color:#ffffff
    style AC fill:#137333,stroke:none,color:#ffffff

    style GCP fill:#e8f0fe,stroke:#aecbfa,color:#202124
    style PS fill:#d2e3fc,stroke:#4285f4,stroke-width:1px,color:#174ea6
    style FS fill:#d2e3fc,stroke:#4285f4,stroke-width:1px,color:#174ea6
    style MS fill:#d2e3fc,stroke:#4285f4,stroke-width:1px,color:#174ea6

    linkStyle 0,1 stroke:none
    linkStyle 2 stroke:#fbbc04,stroke-width:2px
```

### **13.2 Connect Cloud Run to Memorystore**

- Let’s review how you can **connect** to a **Memorystore for Redis instance** from your Cloud Run service.
- **Memorystore** is a Google Cloud service that provides a **highly available, scalable**, and **secure in-memory cache solution** for **Redis** and **Memcached**.
- To connect to a Memorystore for Redis instance from your Cloud Run service, you
use **Serverless VPC Access**.
- To connect to your Redis instance, your Cloud Run service needs access to the Redis instance's authorized VPC network. To enable this access, you need a **Serverless VPC Access connector**.
- Once you’ve determined your Redis instance’s authorized VPC network, create a
Serverless VPC Access connector in the same region as your Cloud Run service.
- Then, attach the connector to the Redis instance’s authorized VPC network.
- Read the documentation to learn about [creating a Serverless VPC Access connector](https://docs.cloud.google.com/vpc/docs/configure-serverless-vpc-access?hl=en#creating_a_connector).
- Deploy the service to Cloud Run specifying the name of the connector, and
environment variables for the Redis instance’s host IP address and port.
- Your application code can then use these environment variables to instantiate a client that connects to the Redis instance.

```bash
gcloud run deploy \
--image my-container-image \
--platform managed \
--region us-central1 \
--vpc-connector my-connector \
--set-env-vars \
REDISHOST=[REDIS_IP],REDISPORT=[REDIS_PO
RT]
```

### **13.3 Cloud Run integrations**

- The integrations feature provides a simple Google Cloud console UI and gcloud CLI command that create and configure the resources and services needed for the
specific integration, eliminating the complicated steps that would otherwise be
required.
- Integrations currently let you:
    - Map custom domains to Cloud Run services.
    - Connect a Cloud Run service to a Memorystore for Redis instance.
- There are more integrations that will be supported in the future.
- For more information, refer to the documentation on [connecting to a Memorystore
instance from Cloud Run using integration](https://docs.cloud.google.com/memorystore/docs/redis/connect-redis-instance-cloud-run?hl=en#egress)


### **13.4 Trigger from Pub/Sub**

- We discussed how you can **publish** a **message to a Pub/Sub topic** from a Cloud Run service in the previous module.
- Let’s talk about how you can **trigger a Cloud Run service** by a **message** from a **topic** in **Pub/Sub**.
- You can use **Pub/Sub** to **push messages** to the **endpoint** of your **Cloud Run service**, where the **messages** are subsequently **delivered** to **containers** as **HTTP requests**. 
- The endpoint can be protected using IAM and doesn't need to be public.
- Your **Cloud Run service** must **acknowledge** the **Pub/Sub message** by returning a response within 600 seconds (maximum acknowledgement deadline), otherwise Pub/Sub will redeliver the message, causing a your Cloud Run service to be triggered again.

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'lineColor': '#e8eaed',
    'textColor': '#202124',
    'edgeLabelBackground': '#f8f9fa'
  }
}}%%
flowchart LR
    Client["Client<br/>application"]

    subgraph PubSub["Pub/Sub"]
        direction TB
        Topic["Pub/Sub Topic"]
        Sub["Push<br/>subscription"]
        Topic -.-> Sub
    end

    subgraph CR["Cloud Run"]
        subgraph Rev["Service Revision"]
            Container["Container"]
        end
    end

    Endpoint["<b>HTTPS endpoint:</b><br/>https://*.run.app<br/>https://your.domain"]

    Client -- "Publish message" --> Topic
    Sub --> Container
    Endpoint -.-> Container

    %% Styling: High-contrast light/colored backgrounds for dark mode compatibility
    style Client fill:#137333,stroke:none,color:#ffffff
    style PubSub fill:#e8f0fe,stroke:#aecbfa,color:#202124
    style Topic fill:#1a73e8,stroke:none,color:#ffffff
    style Sub fill:#1a73e8,stroke:none,color:#ffffff
    style CR fill:#f1f3f4,stroke:#dadce0,color:#202124
    style Rev fill:#dadce0,stroke:#bdc1c6,color:#202124
    style Container fill:#fbbc04,stroke:#e37400,color:#202124
    style Endpoint fill:#fef7e0,stroke:#e37400,stroke-width:1px,color:#202124

    linkStyle 0 stroke:#9aa0a6,stroke-width:1.5px,stroke-dasharray: 4 4
    linkStyle 1,2 stroke:#e8eaed,stroke-width:2px
    linkStyle 3 stroke:#e37400,stroke-width:2px,stroke-dasharray: 5 5
```

To integrate your service with Pub/Sub:

- Create a **Pub/Sub topic**.
- Add **code** in your **Cloud Run service** to **respond** to the **Pub/Sub messages** sent to the topic that you created.
    - Your service must **extract the message** from the **request** and **return** an **expected HTTP status response code**.
    - **Success codes**, such as **HTTP 200** or **204**, **acknowledge** complete processing of the Pub/Sub message.
    - **Error codes**, such as **HTTP 400** or **500**, indicate that the message will be **retried**.
- Create a **service account** with the **required permission** (role: **Cloud Run Invoker**) to invoke your Cloud Run service.
- Create a **Pub/Sub push subscription** for the topic that you created, and
**associate** it with the **service account**. Provide your **service’s URL** as the **endpoint URL**. This subscription will send any message that is published to the topic to your service.

### **13.5 Connect Cloud Run to Cloud SQL**

```bash
gcloud run services update my-service
–-add-cloudsql-instances=my-sql-instance-connection
```

- **Cloud SQL** is a **fully-managed database service** for MySQL, PostgreSQL, and SQL Server that lets you set up, manage, and administer relational databases in Google Cloud.
- By default, Cloud SQL assigns a public IP address when you create a new instance.
- To connect to the instance from your Cloud Run service:
    - The service account used by the service must have the appropriate Cloud SQL roles and permissions. (one of Cloud SQL Client, Cloud SQL Admin)
    - Deploy or update your Cloud Run service with the instance connection name of your Cloud SQL instance. You can do this in the Google Cloud console, with the gcloud CLI, or with Terraform.
- You also have the option to assign a private IP address to your Cloud SQL instance. With a private IP address, you can route all egress traffic from your Cloud Run service to the Cloud SQL instance using a Serverless VPC Access connector. To do this, you configure your Cloud Run service to use the connector when you deploy or update the service

- As mentioned previously, when connecting to a Cloud SQL instance with a private IP address, your application will connect directly through Serverless VPC Access.
- For the public IP path, Cloud Run provides encryption and connects using the Cloud SQL Auth proxy using network sockets or a Cloud SQL connector.
- Cloud SQL connectors are language specific libraries that provide encryption and IAM-based authorization when connecting to a Cloud SQL instance.
- Your **application code** will need **access** to the **Cloud SQL instance connection name**, **database name**, and **credentials**. It’s recommended to use **Secret Manager** to store the sensitive database credentials, and pass this information to your application as environment variables or mounted as a volume in Cloud Run.
- You should also use a client library that supports connection pools that automatically reconnect broken client connections to the Cloud SQL database.
By using a connection pool, you can also limit the maximum number of connections
used by the service. Cloud Run services are limited to 100 connections per service to a Cloud SQL database. There are also quotas and limits imposed by Cloud SQL. 
- For more information, refer to the [documentation](https://docs.cloud.google.com/sql/docs/quotas?hl=en).

### Summary:
- Use Cloud Run to connect to supported Google Cloud services from your
application using the client libraries that those services provide.
- Use a per-service identity (service account) to restrict the APIs and resources
that your Cloud Run service can access.
- Connect to a Memorystore for Redis instance from your Cloud Run service
with Serverless VPC Access.
- Use Pub/Sub to push messages to the endpoint of your Cloud Run service,
where the messages are then delivered to containers as HTTP requests.
- Use Secret Manager to store sensitive database credentials, and pass this
information to your service as environment variables or mounted as a volume
in Cloud Run.

---

## **14. Using Pub/Sub with Cloud Run**


### Summary:
- 

---
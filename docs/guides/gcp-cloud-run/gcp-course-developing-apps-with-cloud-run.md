# **Developing Applications with Cloud Run on Google Cloud**

Cloud Run provides a **fully-managed compute** to **run containers**, simplifying running containerised workloads and abstracting away infrastructure management.

## **Learning Objectives**

1. Understand the **fundamentals of Cloud Run**, including the **resource model**, **container lifecycle** and **autoscaling**
2. **Develop** and **test applications locally** before deploying to Cloud Run
3. Use **Service Identity** and **IAM** (Identity and Access Management) with Cloud Run
4. **Integrate** Cloud Run applications with Google Cloud Services


## **1. Fundamentals of Cloud Run**

### **1.1 What is Cloud Run?**

- Cloud Run is a **fully managed compute platform** that lets you **deploy** and **run containers** directly on top of Google's infrastructure
- If you can build a container image of your application code written in any language, you can deploy the application on Cloud Run
- Cloud Run works well with other Google Cloud services

```mermaid
flowchart LR
    subgraph CloudRunCard["<b>What is Cloud Run?</b><br/><i>Fully Managed Compute Environment to Deploy & Scale Containerized Apps</i>"]
        direction LR
        C["📦<br/><b>CONTAINER</b>"] -->|Deploy & Scale| CR(("🚀<br/><b>CLOUD RUN</b>"))
        CR --> H["🖥️<br/><b>HTTPS</b><br/>https://"]
    end

    style CloudRunCard fill:#fffdf7,stroke:#333,stroke-width:2px
    style C fill:#ffffff,stroke:#333,stroke-width:1.5px
    style CR fill:#e8f0fe,stroke:#f9ab00,stroke-width:2.5px
    style H fill:#ffffff,stroke:#333,stroke-width:1.5px
```
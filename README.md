# AWS Elastic File System (EFS) - Scalable Shared Storage Implementation

## 🚀 Project Overview
This project demonstrates the implementation and configuration of **Amazon EFS (Elastic File System)** to provide secure, concurrent, and shared storage access for multiple EC2 instances.

The goal was to architect a storage solution that ensures **High Availability (HA)** and **Persistence** for stateful applications or content management systems running on AWS.

## 🏗️ Architecture & Technologies
* **Amazon EFS:** Scalable, fully managed network file system (NFSv4 protocol).
* **Amazon EC2:** Linux-based Web Servers acting as NFS clients.
* **Security Groups:** Network traffic isolation and access control.
* **VPC & Subnets:** Multi-AZ network configuration.

```mermaid
graph TD
    subgraph VPC [VPC Cloud Network]
        style VPC fill:#f9f9f9,stroke:#333,stroke-width:2px
        
        subgraph AZ1 [Availability Zone A]
            style AZ1 fill:#e1f5fe,stroke:#0277bd,stroke-dasharray: 5 5
            EC2_A[🖥️ EC2 Server A]
            MT_A[🔗 Mount Target A]
        end

        subgraph AZ2 [Availability Zone B]
            style AZ2 fill:#e1f5fe,stroke:#0277bd,stroke-dasharray: 5 5
            EC2_B[🖥️ EC2 Server B]
            MT_B[🔗 Mount Target B]
        end

        EFS[🗄️ Amazon EFS File System]
        style EFS fill:#ff9900,stroke:#e65100,stroke-width:2px,color:white
    end

    %% Connections
    EC2_A -- "NFS Traffic (Port 2049) / TLS" --> MT_A
    EC2_B -- "NFS Traffic (Port 2049) / TLS" --> MT_B
    
    MT_A -.-> EFS
    MT_B -.-> EFS

    %% Security Group Logic
    SG_NOTE[🛡️ Security Group Chaining: <br/>Allowed traffic from Web_Server_SG only]
    style SG_NOTE fill:#fff3e0,stroke:#ffb74d,stroke-dasharray: 5 5
    
    SG_NOTE -.-> MT_A
    SG_NOTE -.-> MT_B
```
## 🛠️ Implementation Steps

### 1. Security & Network Isolation
Applied the "Least Privilege" principle to secure the file system traffic.
* Created a dedicated **Security Group** for EFS (`PetModels-EFS-1-SG`).
* **Critical Configuration:** Utilized **Security Group Chaining (Referencing)** instead of static IP allow-listing.
    * Allowed inbound traffic on **NFS (Port 2049)** only from instances belonging to the `Web_Server_SG`.
    * This ensures dynamic scalability; new web servers automatically gain access without manual firewall updates.

### 2. EFS File System Configuration
* **Storage Class:** Selected `Regional` (Multi-AZ) for data durability across multiple zones.
* **Performance Mode:** Configured `Bursting Throughput` to handle spiky web traffic cost-effectively.
* **Mount Targets:** Initially deployed in a single Availability Zone, then scaled the architecture by adding new Mount Targets in secondary zones (`us-east-1b`) to ensure high availability.

### 3. Client-Side Configuration & Mounting
Configured Linux instances to mount the file system securely using DNS names:
```bash
# Installing the Amazon EFS utilities
sudo yum install -y amazon-efs-utils

# Creating the mount point
mkdir data

# Mounting the file system via DNS (TLS enabled)
sudo mount -t efs -o tls fs-xxxxxxxxx:/ data
```
### 4. Verification & Consistency Testing

To validate the shared storage architecture, I performed **data consistency checks** across distinct Availability Zones:

*  **Write Operation:** Created a log file inside the shared mount directory (`/data`) on **Server A**.
*  **Data Simulation:** Appended system logs to the file to simulate active write operations.
*  **Read Verification:** Accessed **Server B** (located in a different Availability Zone) and successfully read/modified the same file.

✅ **Result:** Confirmed instant **cross-zone synchronization** and data persistence.

---

### 💡 Key Takeaways & Technical Insights

* **Stateless Architecture:** Successfully decoupled storage from compute. This allows EC2 instances to be terminated or replaced without data loss, as all state is persisted in EFS.
* **Security Group Chaining:** Mastered the concept of referencing **Security Group IDs** rather than IP addresses. This enhances security and reduces maintenance overhead.
* **Multi-AZ Resilience:** Demonstrated how Amazon EFS provides high availability by allowing concurrent access from multiple Availability Zones, ensuring business continuity during AZ failures.



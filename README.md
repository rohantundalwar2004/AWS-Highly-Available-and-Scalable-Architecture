# ☁️ AWS Highly Available and Scalable Architecture

<p align="center">
  <strong>Production-Style AWS Infrastructure | Multi-AZ | High Availability | Scalability</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/Region-ap--south--1-blue" />
  <img src="https://img.shields.io/badge/Architecture-Multi--AZ-success" />
  <img src="https://img.shields.io/badge/Compute-EC2-orange" />
</p>

---

## 🌐 Project Overview

This project demonstrates the design and configuration of a production-style AWS infrastructure focused on **high availability, scalability, network segmentation, and secure access**.

The architecture uses a custom Amazon VPC distributed across two Availability Zones, with public and private subnets, an Internet Gateway, two NAT Gateways, EC2 instances, an Application Load Balancer, and an Auto Scaling Group.

Application servers are deployed in private subnets, while public-facing infrastructure provides internet connectivity and administrative access.

**AWS Region:** Asia Pacific (Mumbai) — `ap-south-1`

---

## 🎯 Problem Statement

Applications hosted on a single server or within a single Availability Zone can become vulnerable to infrastructure failures, limited scalability, and unnecessary exposure to the public internet.

A production environment needs an architecture that supports:

- Separation of public-facing and private application resources.
- Secure administrative access to private EC2 instances.
- Controlled outbound internet connectivity.
- Distribution of incoming application traffic.
- Compute capacity across multiple Availability Zones.
- Scalable infrastructure that can adapt to application demand.

This project addresses these requirements through AWS networking, compute, load balancing, and scaling services.

---

## 🏛️ Architecture Design

The infrastructure follows a multi-tier network design with separate public and private subnets across two Availability Zones.

### Architecture Diagram

```mermaid
flowchart TB
    INTERNET(("Internet"))
    IGW["Internet Gateway"]

    INTERNET --> IGW

    subgraph VPC["AWS VPC — AWS-Architecture | ap-south-1"]
        direction TB

        ALB["Internet-facing Application Load Balancer"]
        TG["Application Load Balancer Target Group"]

        JUMP["Jump Server"]

        subgraph AZ1["Availability Zone 1a — ap-south-1a"]
            direction TB

            subgraph PUB1["Public Subnet 1a"]
                NAT1["NAT Gateway 1a"]
            end

            subgraph PRIV1["Private Subnet 1a"]
                RT1["Private Route Table 1a"]
                EC2A["Private EC2 Instance 1"]
            end
        end

        subgraph AZ2["Availability Zone 1b — ap-south-1b"]
            direction TB

            subgraph PUB2["Public Subnet 1b"]
                NAT2["NAT Gateway 1b"]
            end

            subgraph PRIV2["Private Subnet 1b"]
                RT2["Private Route Table 1b"]
                EC2B["Private EC2 Instance 2"]
            end
        end

        LT["EC2 Launch Template"]
        ASG["Auto Scaling Group"]

        ALB --> TG
        TG --> EC2A
        TG --> EC2B

        JUMP -. "Administrative SSH" .-> EC2A
        JUMP -. "Administrative SSH" .-> EC2B

        RT1 --> NAT1
        RT2 --> NAT2

        LT --> ASG
        ASG -. "Manages EC2 capacity" .-> EC2A
        ASG -. "Manages EC2 capacity" .-> EC2B
    end

    IGW --> ALB
    IGW --> JUMP
    NAT1 --> IGW
    NAT2 --> IGW
```

*Logical representation of the project architecture. The Internet Gateway is attached to the VPC and is displayed above the VPC for clarity. The diagram represents the intended traffic and management relationships, not a verified end-to-end ALB or failover test.*

### 🧩 Architecture Components

| Layer | AWS Services | Purpose |
|---|---|---|
| Networking | VPC, Subnets, Route Tables | Network isolation and traffic routing |
| Internet Connectivity | Internet Gateway, NAT Gateways | Public connectivity and private outbound access |
| Security | Security Groups, Jump Server | Network access control and administration |
| Compute | Amazon EC2 | Application hosting |
| Load Distribution | Application Load Balancer, Target Group | Application traffic distribution |
| Scalability | Launch Template, Auto Scaling Group | EC2 capacity management |

---

## 🌍 Network Infrastructure

### Custom VPC

A dedicated Virtual Private Cloud provides an isolated networking environment for the application infrastructure.

**Key components:**
- Custom VPC named `AWS-Architecture`.
- AWS Region: `ap-south-1`.
- Two Availability Zones.
- Public and private subnet separation.
- Dedicated route tables.
- Internet Gateway.
- Two NAT Gateways.

![VPC Details](./screenshots/VPC%20details.png)

### VPC Resource Map

The VPC resource map provides a visual overview of the network resources and their relationships.

![VPC Resource Map](./screenshots/VPC%20Resource%20Map.png)

### Subnet Architecture

The infrastructure separates public-facing resources from private application servers.

**Public Subnets**
- Internet-facing infrastructure.
- Internet Gateway connectivity through route tables.
- Public-facing load-balancing and administrative access components.
- NAT Gateway placement.

![Public Subnet](./screenshots/Public%20Subnet.png)

**Private Subnets**
- Application EC2 instances.
- No direct inbound internet exposure.
- Outbound connectivity through NAT Gateways.

![Private Subnets](./screenshots/Private%20Subnets.png)

### Internet Gateway

The Internet Gateway is attached to the VPC and enables internet connectivity for resources in public subnets through their associated route tables.

![Internet Gateway](./screenshots/Internet%20Gateway.png)

### NAT Gateway Architecture

NAT Gateways provide outbound internet connectivity for private subnet resources without requiring public IP addresses on the application servers.

Separate NAT Gateways were configured across the two Availability Zones to support AZ-local outbound connectivity.

**NAT Gateway — Availability Zone 1a**

![NAT Gateway Availability Zone 1a](./screenshots/NAT%20Gateway%20-%20Availability%20Zone%201a.png)

**NAT Gateway — Availability Zone 1b**

![NAT Gateway Availability Zone 1b](./screenshots/NAT%20Gateway%20-%20Availability%20Zone%201b.png)

### Route Table Architecture

Route tables control how traffic moves between public and private network layers.

**Public Route Table**

Configured for public subnet internet routing through the Internet Gateway.

![Public Route Table](./screenshots/Public%20Route%20Table.png)

**Private Route Table — Availability Zone 1a**

Configured to route outbound internet traffic through the NAT Gateway in the first Availability Zone.

![Private Route Table Availability Zone 1a](./screenshots/Private%20Route%20Table%20-%20Availability%20Zone%201a.png)

**Private Route Table — Availability Zone 1b**

Configured to route outbound internet traffic through the NAT Gateway in the second Availability Zone.

![Private Route Table Availability Zone 1b](./screenshots/Private%20Route%20Table%20-%20Availability%20Zone%201b.png)

---

## 🔐 Security and Administrative Access

### Security Groups

Security Groups were configured to control inbound and outbound traffic between the infrastructure components.

They provide resource-level network access control and help restrict unnecessary communication.

![Security Group](./screenshots/Security%20Group.png)

### Jump Server

A Jump Server provides an administrative access point for reaching EC2 instances deployed in private subnets.

Instead of exposing private application servers directly to the internet, administrative SSH access is routed through the Jump Server.

![Jump Server](./screenshots/Jump%20Server%20.png)

---

## 🖥️ Compute Infrastructure

### Amazon EC2 Instances

EC2 instances provide the compute capacity for hosting the application within the private network.

The application servers are distributed across the two Availability Zones.

![EC2 Instances](./screenshots/EC2%20Instances.png)

---

## ⚖️ Load Balancing Architecture

### Application Load Balancer

An Application Load Balancer provides the application traffic entry point and is designed to distribute incoming requests across registered application targets.

It supports application-level traffic management across the backend infrastructure.

![Application Load Balancer](./screenshots/Load%20Balancer.png)

### Target Group

The Target Group defines the backend targets associated with the load-balancing configuration.

It provides the registration and health-check configuration for application targets.

![Target Group](./screenshots/Target%20Group%20Evidence.png)

---

## 📈 Auto Scaling Architecture

### Launch Template

A Launch Template defines the EC2 instance configuration used by the Auto Scaling Group.

It provides a reusable configuration for launching application instances.

![Launch Template](./screenshots/Launch%20Template%20Evidence.png)

### Auto Scaling Group

The Auto Scaling Group manages EC2 application capacity according to its configured capacity settings.

It is designed to support application capacity management across the configured Availability Zones.

![Auto Scaling Group Configuration](./screenshots/Auto%20Scaling%20Group%20Configuration.png)

### Instance Management

The instance management view provides visibility into the EC2 instances associated with the Auto Scaling Group.

![Auto Scaling Instance Management](./screenshots/Auto%20Scaling%20Instance%20Management.png)

---

## 🚀 Application Deployment Verification

Application availability was checked from both private application servers.

The screenshots below provide evidence of the application response from each backend server.

### Application from Private Server 1

![Application from Private Server 1](./screenshots/Application%20from%20Private%20Server%201.png)

### Application from Private Server 2

![Application from Private Server 2](./screenshots/Application%20from%20Private%20Server%202.png)

---

## 🛠️ Technical Skills Demonstrated

- Amazon VPC and subnet architecture.
- Public and private network segmentation.
- Internet Gateway and NAT Gateway configuration.
- Route table configuration and traffic routing.
- Security Group configuration.
- Secure administrative access using a Jump Server.
- Amazon EC2 infrastructure.
- Application Load Balancer and Target Groups.
- Launch Templates and Auto Scaling Groups.
- Multi-Availability Zone infrastructure design.
- AWS infrastructure troubleshooting.

---

## 🔮 Future Enhancements

Potential improvements to extend the architecture:

- Configure HTTPS using AWS Certificate Manager.
- Integrate Amazon CloudWatch monitoring and alarms.
- Add centralized logging and observability.
- Introduce an RDS database in private subnets.
- Implement infrastructure provisioning through Terraform.
- Establish a CI/CD deployment pipeline.
- Perform documented load and failover testing.

---

## 📁 Repository Structure

```text
AWS-Highly-Available-and-Scalable-Architecture/
│
├── screenshots/
│   ├── VPC details.png
│   ├── VPC Resource Map.png
│   ├── Public Subnet.png
│   ├── Private Subnets.png
│   ├── Internet Gateway.png
│   ├── NAT Gateway - Availability Zone 1a.png
│   ├── NAT Gateway - Availability Zone 1b.png
│   ├── Public Route Table.png
│   ├── Private Route Table - Availability Zone 1a.png
│   ├── Private Route Table - Availability Zone 1b.png
│   ├── Security Group.png
│   ├── Jump Server .png
│   ├── EC2 Instances.png
│   ├── Load Balancer.png
│   ├── Target Group Evidence.png
│   ├── Launch Template Evidence.png
│   ├── Auto Scaling Group Configuration.png
│   ├── Auto Scaling Instance Management.png
│   ├── Application from Private Server 1.png
│   └── Application from Private Server 2.png
│
├── .gitignore
└── README.md
```

---

## 🏁 Conclusion

This project demonstrates the design and configuration of a multi-AZ AWS infrastructure using core networking, compute, security, load-balancing, and scaling services.

It provides practical exposure to building a structured cloud environment with public and private network layers, controlled connectivity, administrative access, and scalable application infrastructure.

**A hands-on implementation focused on understanding how production-style AWS infrastructure is structured and managed.**

---

<p align="center">
  <strong>Built with ☁️ AWS | Learning by Building | Growing Through Hands-on Practice</strong>
</p>

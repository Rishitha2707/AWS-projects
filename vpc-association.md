# Production-Grade Cloud Networking Project

## Enterprise VPC Design with Multi-Size Subnets & Controlled Internet Access

---

## 1. Project Overview

### Project Title

**Enterprise VPC Design with Multi-Size Subnets & Controlled Internet Access**

### Objective

The objective of this project is to design and implement a scalable, secure, and production-ready AWS VPC architecture that:

* Supports multiple workloads with different IP capacity requirements
* Implements structured subnet segmentation
* Provides controlled internet access
* Follows enterprise-grade CIDR planning best practices
* Ensures long-term scalability and maintainability

This network design acts as a shared foundation layer that can support future application growth without requiring redesign.

---

## 2. Business Scenario

The organization is building a centralized cloud network platform to host:

* Administrative and operations services
* Public-facing web platforms
* Application backend services
* Internal tools and shared services
* High-scale container and platform workloads

The network must be designed once and remain expandable for multiple years of growth.

---

## 3. Task 1 – CIDR Planning & VPC Design

### Requirement

* Single VPC
* Must support 6 differently sized subnets
* Must allow future expansion
* CIDR block must not be smaller than /16

### Selected VPC CIDR

**VPC CIDR: 10.0.0.0/16**

### Reasoning

* Provides 65,536 total IP addresses
* Large enough for enterprise workloads
* Industry standard private addressing range
* Allows flexible subnet segmentation
* Prevents early IP exhaustion

<img width="1116" height="401" alt="Screenshot 2026-01-28 125144" src="https://github.com/user-attachments/assets/10170a36-be3e-4368-9f5e-aec7a936b062" />

<img width="1670" height="816" alt="Screenshot 2026-01-28 125205" src="https://github.com/user-attachments/assets/031b6676-7f09-4f94-9481-898927ab5232" />

---

## 4. Task 2 – Subnet Design (Unequal Size Architecture)

### Design Strategy

The subnet design follows **VLSM (Variable Length Subnet Masking)** principles:

* Largest subnet allocated first
* No overlapping CIDR blocks
* Proper network boundary alignment
* Efficient IP utilization

### Subnet Requirements

| Subnet Name | Purpose                 | Required IPs | CIDR |
| ----------- | ----------------------- | ------------ | ---- |
| Shared      | Large Internal Services | ~8192        | /19  |
| Platform    | Containers / Tools      | ~4096        | /20  |
| App         | Application Tier        | ~2048        | /21  |
| Web         | Web Tier                | ~1024        | /22  |
| Edge        | Ingress / Load Balancer | ~512         | /23  |
| Admin       | Bastion / Operations    | ~256         | /24  |

### Final Subnet Allocation

| Subnet Name | CIDR         | IP Range                |
| ----------- | ------------ | ----------------------- |
| Shared      | 10.0.0.0/19  | 10.0.0.0 – 10.0.31.255  |
| Platform    | 10.0.32.0/20 | 10.0.32.0 – 10.0.47.255 |
| App         | 10.0.48.0/21 | 10.0.48.0 – 10.0.55.255 |
| Web         | 10.0.56.0/22 | 10.0.56.0 – 10.0.59.255 |
| Edge        | 10.0.60.0/23 | 10.0.60.0 – 10.0.61.255 |
| Admin       | 10.0.62.0/24 | 10.0.62.0 – 10.0.62.255 |

### Design Validation

* All subnets fit within 10.0.0.0/16
* No CIDR overlap
* Correct network boundary alignment
* Capacity matches workload demand

<img width="1571" height="518" alt="Image" src="https://github.com/user-attachments/assets/cb84c3ef-2376-4ed1-bf56-e5c15b58090e" />

<img width="1457" height="519" alt="Image" src="https://github.com/user-attachments/assets/075b2bf1-5af9-4573-8b2b-16822b2f09c5" />

<img width="1545" height="507" alt="Image" src="https://github.com/user-attachments/assets/7c9e2d61-f6d5-459e-9a3e-313cebb93984" />

<img width="1539" height="521" alt="Image" src="https://github.com/user-attachments/assets/f4601ea6-5e32-443e-9389-ff01f12465dd" />

<img width="1564" height="521" alt="Image" src="https://github.com/user-attachments/assets/ee5d5f2a-9cb8-423a-a4f3-d3c4bb41d1ac" />

<img width="1423" height="517" alt="Image" src="https://github.com/user-attachments/assets/445e373b-a192-488f-999d-4963245aeaad" />

<img width="1919" height="902" alt="Image" src="https://github.com/user-attachments/assets/180ddc1a-7e91-40f2-b75c-43a9720d73ea" />

---

## 5. Task 3 – Internet Gateway Implementation

### Objective

Provide controlled internet access to selected public-facing subnets.

### Implementation Steps

* Created one Internet Gateway (IGW)
* Attached IGW to the VPC

<img width="1919" height="660" alt="Screenshot 2026-01-28 115848" src="https://github.com/user-attachments/assets/064a5d52-acfb-47cf-a5a7-4e7c0dbfe3a2" />

<img width="1919" height="469" alt="Screenshot 2026-01-28 115910" src="https://github.com/user-attachments/assets/8a557b2f-af79-40ac-8d72-149f668f009c" />

<img width="1619" height="503" alt="Screenshot 2026-01-28 115933" src="https://github.com/user-attachments/assets/1b1b46d1-7896-42f3-a42d-c105c0134a2b" />


### Purpose

The Internet Gateway provides:

* Outbound internet access for public subnets
* Inbound connectivity for internet-facing services
* High availability and horizontal scaling by AWS default

---

## 6. Task 4 – Route Table Architecture

### Design Approach

Separate routing domains were created to isolate public and private workloads.

### Route Tables Created

| Route Table | Associated Subnets         | Routes               |
| ----------- | -------------------------- | -------------------- |
| Public-RT   | Admin, Edge                | 0.0.0.0/0 → IGW      |
| Private-RT  | Web, App, Platform, Shared | Local VPC route only |

### Design Principle

* Public subnets require direct internet connectivity
* Private subnets remain isolated from the public internet
* Internal traffic is handled using the default local VPC route

<img width="1919" height="767" alt="Screenshot 2026-01-28 120255" src="https://github.com/user-attachments/assets/a9cf2c28-ff88-4f51-ad6d-40ee876315b4" />

<img width="1919" height="566" alt="Screenshot 2026-01-28 120508" src="https://github.com/user-attachments/assets/5b5deb7c-1748-4884-aa53-8e673f8dbf34" />

<img width="1614" height="600" alt="Screenshot 2026-01-28 120524" src="https://github.com/user-attachments/assets/f9011330-d2c5-4ed9-99b1-fdb7a20e8c61" />


<img width="1916" height="733" alt="Screenshot 2026-01-28 120413" src="https://github.com/user-attachments/assets/d70e75ae-0d60-4df3-90ab-4b77775cb907" />

<img width="1919" height="459" alt="Screenshot 2026-01-28 120552" src="https://github.com/user-attachments/assets/7c593fec-4ea3-478c-a442-dcbbf1287fd4" />


---

## 7. Task 5 – Route Table Association

### Explicit Associations

| Subnet   | Route Table |
| -------- | ----------- |
| Admin    | Public-RT   |
| Edge     | Public-RT   |
| Web      | Private-RT  |
| App      | Private-RT  |
| Platform | Private-RT  |
| Shared   | Private-RT  |

### Best Practice Applied

* Main route table was not used
* All subnet associations were explicitly configured
* Prevents accidental exposure of private workloads

<img width="1919" height="797" alt="Screenshot 2026-01-28 121048" src="https://github.com/user-attachments/assets/29f0ee4b-1af8-4e1f-b978-724c104433fd" />

<img width="1919" height="812" alt="Screenshot 2026-01-28 121116" src="https://github.com/user-attachments/assets/ef57d6f8-dace-46a5-9dba-daf4e178c3e3" />


---

## 8. Task 6 – Security-Driven Network Behavior

### Internet Access Policy

| Subnet Group               | Internet Access |
| -------------------------- | --------------- |
| Admin, Edge                | Allowed         |
| Web, App, Platform, Shared | Blocked         |

### Internal Communication

All subnets can communicate internally through:

* Default local VPC routing
* Private IP networking

### Security Outcome

* Attack surface reduced
* Backend services protected
* Only controlled entry points exposed


<img width="1606" height="572" alt="Screenshot 2026-01-28 121440" src="https://github.com/user-attachments/assets/b563b692-fe00-4971-80af-272f6fcd9e5b" />

<img width="1579" height="517" alt="Screenshot 2026-01-28 121455" src="https://github.com/user-attachments/assets/c7d8f194-8dd1-4630-b851-c92a25c30608" />

<img width="1596" height="513" alt="Screenshot 2026-01-28 121507" src="https://github.com/user-attachments/assets/d48547bf-da89-4999-876f-64dd6eae2830" />

---

## 9. Task 7 – Validation & Testing

### Public Subnet Validation
Create 2 public instances in public subnets

<img width="1649" height="328" alt="Screenshot 2026-01-28 122114" src="https://github.com/user-attachments/assets/222f0038-20e5-4b4d-ae92-bc5549ac1ac1" />


<img width="1029" height="595" alt="Screenshot 2026-01-28 123216" src="https://github.com/user-attachments/assets/c7568d81-06ee-49ff-84a7-ec9e8363c3de" />

Instances in Admin and Edge subnets:

* Successfully accessed the internet
* Verified using outbound connectivity tests

Reason:

* Route table contains IGW route
* IGW attached to VPC

### Private Subnet Validation

Instances in Web, App, Platform and Shared subnets:

* Could not access the internet

Reason:

* No default route to IGW
* Only local routing enabled

### Internal Communication Test

All subnets were able to:

* Communicate with each other
* Exchange traffic using private IPs

Reason:

* AWS automatically provides local VPC routing

---

## 10. Task 8 – Failure & Audit Scenarios

### Scenario 1: IGW Detached

Impact:

* All internet connectivity stops
* Public subnets become isolated
* Internal traffic remains unaffected

---

### Scenario 2: Private Subnet Associated with Public Route Table

Impact:

* Private subnet becomes internet-accessible
* Backend services exposed
* Security risk introduced

---

### Scenario 3: Incorrect CIDR Boundary Allocation

Example:

Starting a /19 subnet at an incorrect IP such as 10.0.5.0

Impact:

* Breaks subnet alignment
* Causes overlapping IP ranges
* Results in AWS validation errors
* Makes routing unpredictable

---

### Scenario 4: Future Growth Support

This design supports scaling by:

* Leaving unused IP space in VPC
* Allowing new subnets to be added
* Supporting additional Availability Zones
* Enabling hybrid networking extensions

---

## 11. Architecture Overview

### Logical Layout

```
Internet
    |
  IGW
    |
---------------------
|    Public Layer    |
| Admin     Edge     |
---------------------
        |
-----------------------------
|        Private Layer        |
| Web | App | Platform | Shared |
-----------------------------
```

---

## 12. Traffic Flow Explanation

### Public Traffic Flow

Internet → IGW → Public Route Table → Admin / Edge Subnets

---

### Private Traffic Flow

Private Subnets → Local VPC Routing → Internal Communication Only

No path exists to the internet.

---

## 13. Project Outcomes

This implementation achieved:

* Enterprise-grade IP planning
* Secure subnet isolation
* Controlled internet access
* Scalable network architecture
* Production-ready design principles

---

## 14. Conclusion

This project demonstrates professional-level AWS networking design by combining:

* Correct CIDR planning
* VLSM subnet allocation
* Secure routing architecture
* Internet access control
* Real-world enterprise network principles

The architecture is suitable for hosting multi-tier production applications and can scale with business growth without major redesign.

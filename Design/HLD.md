# **High-Level Design: Tattoo Artist Directory MVP**

---

# **0\. Document Control**

---

## **0.1. Revision History**

| Version | Date         | Description   | Author  |
| :------ | :----------- | :------------ | :------ |
| 1.0     | 01, Dec 2026 | Initial Draft | Artemis |

## **0.2. Reviewer List**

| Name                     | Role                     |
| :----------------------- | :----------------------- |
| _\[Stakeholder Name\]_   | _\[Stakeholder Role\]_   |
| _\[Lead Engineer Name\]_ | _\[Lead Engineer Role\]_ |

## **0.3. Executive Summary**

This document outlines the High-Level Design (HLD) for 'MTG Bridge', a Single Page Application (SPA) that acts as a hub-and-spoke synchronization and translation engine across MTG platforms.

MTG Bridge is fundamentally a data engineering and software architecture project, with a user interface built around it.

### **0.3.1 Vision**

To create an easy to use tool that allows users to sync data across multiple platforms used to facilitate playing and creating decks for MTG Commander. Providing players with a better way to store their collection data, buy lists and deck lists which means less admin time organising and more time for playing and deck crafting.

### **0.3.2 Deliver**

The plan is to incrementally build the application, starting with a minimal viable product (MVP) that will provide utility to store a player's collection centrally, allowing them to import and export a document across multiple platforms non-desctructively.

From this MVP, MTG Bridge should become more automated overtime, handling errors gracefully, allowing new modules (websites) to be added, as well as more and different kinds of utility that aim to reduce repetitive, error-prone manual tasks involved with maintaining an MTG collection or decks for those that wish to do so.

---

# **1\. Introduction**

## **1.1. Business Context**

## **1.2. Requirements**

The solution must meet both functional and non-functional requirements as defined in the PRD.

### **1.2.1 Functional Requirements:**

**\*Documentation Note:**To ensure a single source of truth, see **Section 3** of the **Software Requirements Document** for all FRs and their corresponding acceptance criteria.\*

### **1.2.2 Non-Functional Requirements:**

**\*Documentation Note:**To ensure a single source of truth, see **Section 4** of the **Software Requirements Document** for all NFR and their corresponding acceptance criteria.\*

## **1.3. In Scope**

- **Example:** Example

## **1.4. Out of Scope**

- **Example:** Example

## **1.5. Constraints**

- **Technology:**
- **Data Sources:**
- **Resources:** The project is limited by solo developer velocity.

## **1.6. Assumptions**

## **1.7. Risks & Mitigation**

| ID  | Risk | Mitigation |
| :-- | :--- | :--------- |

## **1.8. Key Drivers**

MTG Bridge aims to provide the creator with hands-on experience working on a project from start to finish over a longer timeframe than previously avaliable and facilitate continued learning.

# **2\. Architectural View**

#### **2.1 Considerations \- [EXAMPLE]:**

---

# **3\. Architectural Components**

## **3.1. Introduction & Overview**

**User Request Flow:**

**API Interaction:**

**Data & Search Logic:** For complex search queries, the API Lambda function queries the

**Data Synchronization:**

**Asynchronous Data Aggregation:**

## **3.1. EXAMPLE AWS CloudFront (CDN)**

CloudFront serves as the primary user entry point. It delivers the static Next.js frontend application (hosted in S3) from edge locations for low latency and routes dynamic API requests to API Gateway.

## **4.1. Operational Excellence**

## **4.2. Security**

## **4.3. Reliability**

## **4.4. Performance Efficiency**

## **4.5. Cost Optimization**

## **4.6. Sustainability**

---

# **5\. Deployment View**

## **5.1. Environments**

## **5.2. CI/CD Pipeline**

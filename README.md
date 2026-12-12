# Best Buy Cloud-Native Store

## Final Project Challenge

**Student:** Justin Aroga  
**Student ID:** 041290562  
**Course:** Full-stack Cloud-native Development (CST8915)  
**Institution:** Algonquin College

## 1. Project Overview

This project implements a cloud-native electronic retail store
prototype inspired by Best Buy.

Customers can browse products and submit orders. Employees
can view and fulfill orders through an administration portal.

The solution integrates containerized microservices, managed
Azure services, real-time analytics, and automated CI/CD.

## 2. Architecture

```mermaid
flowchart TD
    Customer --> SF[Store Front]
    Employee --> SA[Store Admin]
    subgraph AKS[Azure Kubernetes Service]
        SF --> PS[Product Service]
        SF --> OS[Order Service]
        SA --> MS[Makeline Service]
        SA --> PS
        AI[AI Service]
    end
    OS --> SB[Azure Service Bus]
    SB --> MS
    MS --> DB[Azure Cosmos DB]
    MS --> EH[Azure Event Hubs]
    EH --> ASA[Azure Stream Analytics]
    ASA --> BS[Azure Blob Storage]
    GH[GitHub Actions] --> DH[Docker Hub]
    DH --> AKS
```

## 3. Azure Services and Design Decisions

| Service | Purpose | Justification |
|---|---|---|
| Azure Kubernetes Service | Container orchestration | Independent deployment and scaling |
| Azure Service Bus Basic | Asynchronous messaging | Managed order queue |
| Azure Cosmos DB Serverless | Order persistence | Consumption-based NoSQL database |
| Azure Event Hubs Basic | Event ingestion | Decoupled analytics pipeline |
| Azure Stream Analytics | Real-time analytics | Managed SQL stream processing |
| Azure Blob Storage LRS | Analytics output | Affordable persistent storage |
| Managed Identity | Authentication | Reduces stored credentials |
| AKS Workload Identity | Pod authentication | Secure Azure service access |

## 4. Application Endpoints

- Customer Store: http://9.160.185.176
- Administration Portal: http://9.160.157.37

## 5. Business Analytics

### Business Question

How many customer orders are fulfilled every minute?

Makeline Service publishes an OrderFulfilled event after
successfully updating the completed order in Cosmos DB.

Azure Stream Analytics aggregates these events and writes
the results to Azure Blob Storage.

### Analytics Query

```sql
SELECT
    System.Timestamp() AS WindowEnd,
    COUNT(*) AS FulfilledOrders
INTO [analyctics-output]
FROM [order-events]
WHERE eventType = 'OrderFulfilled'
AND status = 2
GROUP BY TumblingWindow(minute, 1)
```

### Validation

| Order ID | Event publication time UTC |
|---|---|
| 51176 | 04:36:10 |
| 67262 | 04:36:20 |
| 68359 | 04:36:32 |
| 11972 | 04:36:41 |
| 12342 | 04:36:49 |

Actual Azure Blob Storage output:

```json
{
  "WindowEnd": "2026-12-12T04:37:00.0000000Z",
  "FulfilledOrders": 5
}
```

Expected result: 5 orders.
Actual result: 5 orders.

The analytics output matched the controlled test exactly.

## 6. Infrastructure

- Region: Belgium Central
- AKS cluster: aks-lab9
- AKS tier: Free
- Worker nodes: 2
- VM size: Standard_D2as_v4
- OS disk: 128 GB per node
- Service Bus queue: orders
- Cosmos DB database: bestbuy
- Cosmos DB container: orders
- Event Hub: order-events
- Blob container: analytics-results

## 7. Security

Kubernetes ConfigMaps provide application configuration.
Azure Workload Identity authenticates the application
against Service Bus, Cosmos DB and Event Hubs.

GitHub Actions uses repository secrets for Docker Hub
authentication and Kubernetes deployment credentials.

Sensitive credentials must never be committed to GitHub.

## 8. CI/CD

Each microservice has an independent GitHub Actions
pipeline with four stages:

Build, Test, Release and Deploy.

All six final-project workflows completed successfully.

The inherited unit and integration testing steps are
simulated. Kubernetes rollout verification is performed
against the deployed application.

| Component | Source code | Docker image | Successful pipeline |
|---|---|---|---|
| product-service | [Source](https://github.com/Justin-algonquin/product-service-L8/tree/bestbuy-final) | [Docker Hub](https://hub.docker.com/r/justinjunior/product-service/tags) - bestbuy-final | [Successful run](https://github.com/Justin-algonquin/product-service-L8/actions/runs/48935565536) |
| store-front | [Source](https://github.com/Justin-algonquin/store-front-L8/tree/bestbuy-final) | [Docker Hub](https://hub.docker.com/r/justinjunior/store-front/tags) - bestbuy-final | [Successful run](https://github.com/Justin-algonquin/store-front-L8/actions/runs/48935568067) |
| store-admin | [Source](https://github.com/Justin-algonquin/store-admin-L8/tree/bestbuy-final) | [Docker Hub](https://hub.docker.com/r/justinjunior/store-admin/tags) - bestbuy-final | [Successful run](https://github.com/Justin-algonquin/store-admin-L8/actions/runs/48935570925) |
| makeline-service | [Source](https://github.com/Justin-algonquin/makeline-service-L8/tree/bestbuy-final) | [Docker Hub](https://hub.docker.com/r/justinjunior/makeline-service/tags) - bestbuy-final | [Successful run](https://github.com/Justin-algonquin/makeline-service-L8/actions/runs/48935574616) |
| order-service | [Source](https://github.com/Justin-algonquin/order-service-L8/tree/bestbuy-final) | [Docker Hub](https://hub.docker.com/r/justinjunior/order-service/tags) - bestbuy-final | [Successful run](https://github.com/Justin-algonquin/order-service-L8/actions/runs/48935577382) |
| ai-service | [Source](https://github.com/Justin-algonquin/ai-service-L8/tree/bestbuy-final) | [Docker Hub](https://hub.docker.com/r/justinjunior/ai-service/tags) - bestbuy-final | [Successful run](https://github.com/Justin-algonquin/ai-service-L8/actions/runs/48935580044) |

## 9. Troubleshooting

### Insufficient local disk space

Local Docker builds failed because the Ubuntu virtual
machine ran out of storage.

The build process was moved to GitHub Actions.
All six pipelines subsequently completed successfully.

### Service Bus latency

The administration portal experienced long delays
when retrieving orders from the message queue.

A three-second receive timeout was implemented.
After redeployment, five pending orders appeared
and were successfully fulfilled.

## 10. Starter Code and Modifications

This project extends the CST8915 Lab 8 and Lab 9
microservice applications.

Major modifications include:

- Electronic product catalogue.
- Best Buy-inspired user interfaces.
- Azure-managed messaging and database integration.
- Workload Identity authentication.
- Fulfilled order event publishing.
- Real-time business analytics.
- Independent CI/CD workflows.

## 11. Limitations and Future Improvements

- Implement real automated unit and integration tests.
- Add reliable event delivery and deduplication.
- Implement monitoring and alerting.
- Add HTTPS and production-grade access controls.
- Perform load testing.
- Remove remaining legacy infrastructure dependencies.
- Replace product illustrations with licensed photographs.

## 12. AI Assistance Disclosure

OpenAI ChatGPT assisted with architecture planning,
code modifications, troubleshooting, deployment commands
and documentation.

Reference: https://chatgpt.com/

## 13. Monthly Cost Estimation

Pricing date: December 12, 2026.
Region: Belgium Central.
Currency: CAD.
Billing model: Pay-as-you-go before student credits.

### Monthly assumptions

- 10,000 customer orders.
- 730 operating hours.
- Two AKS worker nodes.
- 100,000 Service Bus operations.
- 1 million Cosmos DB request units.
- 1 GB Cosmos DB storage.
- 10,000 fulfilled order events.
- 1 Event Hubs throughput unit.
- 1 Stream Analytics V2 streaming unit.
- 1 GB blob storage and 10,000 write operations.

| Azure service | Monthly CAD |
|---|---:|
| AKS Free Tier | 0.00 |
| Two Standard_D2as_v4 VMs | 217.39 |
| Two managed disks, assumed P10 | 62.07 |
| Service Bus Basic | 0.01 |
| Cosmos DB Serverless | 0.79 |
| Event Hubs Basic | 15.70 |
| Stream Analytics V2 | 422.52 |
| Blob Storage | 0.11 |
| Three Standard Public IPs | 15.77 |
| Standard Load Balancer allowance | 27.00 |
| Managed Identity | 0.00 |
| **Estimated total** | **761.36** |

Estimated cost per order: CAD 0.0761.

The Azure Retail Prices API was queried in CAD
for Belgium Central.

Stream Analytics is conservatively estimated using
the highest returned Standard V2 hourly rate
of CAD 0.5788.

The exact Stream Analytics billing meter and disk SKU
remain unconfirmed. The Load Balancer amount is a
budget allowance, not a verified regional quote.

Taxes, variable network traffic, external OpenAI API
usage, additional monitoring and legacy storage
are excluded.

This is a planning estimate, not an actual invoice.

### Pricing references

- https://prices.azure.com/api/retail/prices
- https://azure.microsoft.com/en-ca/pricing/calculator/
- https://azure.microsoft.com/en-us/pricing/details/stream-analytics/
- https://azure.microsoft.com/en-us/pricing/details/load-balancer/

## 14. Deployment Instructions

### Prerequisites

- Azure subscription and Azure CLI.
- AKS cluster with OIDC and Workload Identity enabled.
- Azure Service Bus Basic queue named orders.
- Cosmos DB Serverless database and orders container.
- Event Hubs namespace and order-events hub.
- Stream Analytics job and Blob Storage output.
- Managed identity with appropriate data access roles.
- Federated identity linked to bestbuy-sa.
- Docker Hub and GitHub Actions credentials.

### Deployment

Connect to the existing AKS cluster:

    az aks get-credentials -g CST8915-Lab9-RG -n aks-lab9

Review the environment-specific resource identifiers
in the deployment manifests before applying them.

Create the required OpenAI Kubernetes Secrets using
your own credentials and the referenced key names.
Never commit secret values.

Apply the manifests:

    kubectl apply -f "Deployment Files/serviceaccount.json"
    kubectl apply -f "Deployment Files/configmap.json"
    kubectl apply -f "Deployment Files/services.json"
    kubectl apply -f "Deployment Files/deployments.json"

Verify the deployment:

    kubectl get deployments
    kubectl get pods
    kubectl get services

### CI/CD deployment

Push changes to the bestbuy-final branch of the
corresponding microservice repository.

GitHub Actions builds, publishes and deploys the
updated container image to AKS.

### Functional validation

1. Open Store Front.
2. Submit an order.
3. Open Store Admin.
4. Complete the order.
5. Verify persistence in Cosmos DB.
6. Verify the fulfilled event in Makeline logs.
7. Verify the aggregated JSON in Blob Storage.

## 15. Video Demonstration

[Watch the Best Buy Cloud-Native Store demonstration on YouTube](https://youtu.be/d6pOTNCYuDI)

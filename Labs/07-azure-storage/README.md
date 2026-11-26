# Lab 07 — Manage Azure Storage

**Date completed:** 2026-11-26  
**Time spent:** [Add time spent]

## Objective

Create and configure Azure Storage services, including storage accounts, Blob Storage and Azure Files. Explore storage redundancy, lifecycle management, data protection, authentication, authorization and network access restrictions.

## Azure services used

- Azure Storage Account
- Azure Blob Storage
- Azure Files
- Azure Storage Browser
- Azure Virtual Network (VNet)
- Azure Service Endpoints
- Azure Role-Based Access Control (RBAC)
- Shared Access Signatures (SAS)
- Azure Storage Lifecycle Management
- Immutable Blob Storage

## Steps taken

1. Created an Azure Storage Account named `santicata` in East US using Standard performance and Geo-Redundant Storage (GRS).
2. Configured public network access to allow connections from selected networks and added the client IPv4 address.
3. Reviewed storage redundancy and configured a lifecycle management rule named `Movetocool` to move blobs to the Cool tier after 30 days without modification.
4. Created a private Blob Storage container named `data`.
5. Configured a time-based immutable storage policy with a retention period of 180 days.
6. Configured storage account key access and assigned the required Azure data roles:
   - Storage Blob Data Contributor
   - Storage File Data Privileged Contributor
7. Uploaded a file as a Block Blob using the Hot access tier, inside the `securitytest` folder.
8. Generated a Shared Access Signature (SAS) using a User Delegation Key with Read permissions and tested access through an InPrivate browser session.
9. Created an Azure File Share named `share1` using the Transaction Optimized access tier.
10. Used Azure Storage Browser to create and manage the file share and upload a file.
11. Created a Virtual Network named `vnet1` with a default subnet.
12. Configured the `Microsoft.Storage` Service Endpoint on the default subnet.
13. Updated the Storage Account networking configuration to allow access from the selected virtual network and removed the individual client IP address.
14. Tested access through Storage Browser and verified that requests from outside the allowed virtual network were denied.

## Issues encountered

- Encountered a Service Endpoint configuration error during the initial networking setup due to a mismatch between the Virtual Network and Storage Account regions.
- Resolved the Service Endpoint configuration and successfully enabled `Microsoft.Storage` on the default subnet.
- Received an HTTP 403 authorization error when accessing storage data after restricting network access. This was expected because the client was connecting from outside the allowed virtual network.

## Screenshots

### Storage Account and lifecycle management

![Storage Account deployment](./screenshots/LAB07-01.png)

![Lifecycle management rule](./screenshots/LAB07-02.png)

### Blob Storage and SAS

![SAS configuration](./screenshots/LAB07-03.png)

### Azure Files

![Azure File Share configuration](./screenshots/LAB07-04.png)

![File uploaded to Azure File Share](./screenshots/LAB07-05.png)

### Network configuration and access restrictions

![Virtual Network deployment](./screenshots/LAB07-06.png)

![Microsoft.Storage Service Endpoint](./screenshots/LAB07-07.png)

![Network access restriction - HTTP 403](./screenshots/LAB07-08.png)

## Key takeaways

- Azure Storage Accounts provide a unified namespace for Blob Storage, Azure Files, Queues and Tables.
- Storage redundancy options such as LRS, ZRS and GRS help protect data against infrastructure and regional failures.
- Lifecycle management policies automate storage tier transitions and help optimize storage costs.
- Private Blob Containers prevent anonymous access to stored data.
- Immutable Blob Storage provides Write Once, Read Many (WORM) protection through time-based retention policies.
- Shared Access Signatures (SAS) provide controlled and time-limited access to storage resources.
- Azure Files provides managed file shares that can be accessed through SMB.
- Azure Service Endpoints allow Virtual Networks to connect to supported Azure services while restricting network access.

## AZ-104 exam relevance

This lab provides practical experience with the following AZ-104 exam objectives:

- Configure Azure Storage Accounts.
- Configure storage redundancy and replication.
- Configure Blob Storage containers and access levels.
- Configure storage lifecycle management.
- Configure immutable storage policies.
- Configure Shared Access Signatures (SAS).
- Assign Azure Storage data roles using RBAC.
- Configure Azure Files shares.
- Configure storage account networking and Service Endpoints.
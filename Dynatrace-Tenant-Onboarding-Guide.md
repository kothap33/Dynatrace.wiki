Overview
This document outlines the standard procedure to create and configure dedicated Dynatrace tenants for onboarding a new customer. The process ensures proper environment segregation, access control, and governance aligned with modern security practices.


Objective

- Provision separate Dynatrace environments for Production (PRD) and Non-Production (Non-PRD)
- Apply proper naming conventions
- Implement access control using ABAC (Attribute-Based Access Control)
- Grant user access as per client requirements


Prerequisites

- Access to Dynatrace Support Portal
- Required permissions to request tenant creation
- Customer onboarding details


Step-by-Step Procedure
Step 1: Request Tenant Creation

- Raise a request in the Dynatrace Support Portal for creating two tenants: 
- Production (PRD)
- Non-Production (Non-PRD)
- The vendor team will provision the environments and provide: 
- Tenant IDs (Dynamically generated IDs)


Step 2: Update Tenant Friendly Names

- Log in to the Dynatrace account console
- Navigate to Account Settings
- Modify tenant names to meaningful, customer-specific naming conventions
Example Naming Convention:

- CustomerName-PRD
- CustomerName-NPRD


Step 3: Configure Access Control (ABAC Model)

⚠️ Note: RBAC is considered legacy. Use ABAC for all new setups.


Create user groups based on the ABAC model:
1. Admin Role

- Full access to tenant configuration and settings
- Manage integrations, alerts, and user access
2. Writer Role

- Create and modify dashboards, alerts, and configurations
- Limited administrative capabilities
3. Reader Role

- Read-only access to dashboards, logs, and monitoring data
- No modification privileges


Step 4: Provide User Access

- Assign users to appropriate groups based on client requirements
- Follow least privilege principle
- Validate access by performing role-based testing


Best Practices

- Always maintain separate tenants for PRD and Non-PRD environments
- Use consistent naming standards across all tenants
- Prefer ABAC over RBAC for scalability and fine-grained access control
- Regularly audit user access and permissions
- Document all onboarding activities for compliance


Summary
By following this process, teams can ensure secure, scalable, and standardized Dynatrace tenant onboarding aligned with modern access control practices.


References

- Dynatrace Documentation (Accounts & Access Management)
- Internal Onboarding Guidelines


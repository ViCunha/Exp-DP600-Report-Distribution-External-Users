# Introduction

This lab explores secure report distribution to external users by using Microsoft Fabric, Power BI Apps, Row-Level Security (RLS), and fixed identity authentication. The exercise demonstrates how to publish governed analytical content to external partners while ensuring that data visibility is restricted according to business requirements.

# General Evaluation

⭐⭐⭐☆☆

The lab focuses on implementing a secure content sharing architecture and validating how external users consume reports through a Power BI App while respecting security policies defined in a semantic model.

# Key Aspects

- Microsoft Fabric Workspace
- Lakehouse
- Semantic Model
- Power BI Report
- Power BI App
- Row-Level Security (RLS)
- Fixed Identity Authentication
- External User Sharing
- Audience Configuration
- Security Validation

# Architecture & Environment

## Components

- Microsoft Fabric
- Lakehouse
- Semantic Model
- Power BI Report
- Power BI App
- Microsoft Entra ID
- External Users (B2B)

## Architecture Overview

```text
Azure SQL Server
    │
    ▼
Semantic Model
    │
    ▼
Power BI Report
    │
    ▼
Power BI App
    │
    ▼
External Partners
```

## Security Model

```text
External Partner
         │
         ▼
 Power BI App
         │
         ▼
 Semantic Model
         │
         ▼
  Row-Level Security
         │
         ▼
     Data Access
```

## Prerequisites

- Active Microsoft Fabric Capacity or Trial
- Fabric Workspace
- Lakehouse
- Semantic Model
- Power BI Report
- Access to invite an external Microsoft Entra ID B2B user
- Workspace Admin permissions

# Workflow

## Activity 1: Create the Source Environment

This activity creates the baseline environment used for secure report distribution.


### Create Azure Resources

- [X] Deploy an Azure SQL Database.
- [X] Implement the networking needed rules.
- [X] Verify these providers are registered in the subscription:
- Microsoft.Sql
- Microsoft.Storage
- Microsoft.PowerPlatform

### Create Workspace Resources

- [X] Open Microsoft Fabric.
- [X] Create a new workspace named `Exp-DP600-Report-Distribution-External-Users`.
- [X] Define a workspace identity. 
- [X] Create a report and get data from Azure SQL Database.
- Select Fixed Identity using organizational credentials.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/de77df9b-2bde-446f-b3b6-c1ba57165099" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/1690b2a9-f76b-4aec-836f-19ed02b32335" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/ab856ea6-11c9-4305-a25e-0fba70ca2e97" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/06b0eac9-7bda-40c3-8ec9-28db54afd12e" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/416b1596-8d74-4ff0-ba84-db9b4616cd6f" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/9d7f4afb-d1a3-4623-b64b-f6d44bfb8db7" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/f46dca2b-0264-4838-80bf-e67f6116e4aa" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/0707f911-8452-40c2-aac1-623a53222d66" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/c5dc73dd-5278-4769-9153-2b5d9daa6d55" />

### Validate the Environment

- [X] Confirm successful dataset loading.
- [X] Confirm semantic model creation.
- [X] Confirm report rendering.

### Expected Result

The workspace contains:

```text
FabricSecurityLab
│
├── Azure SQL Server
├── Semantic Model
└── Report
```

---

## Activity 2: Create Regional Security Rules

This activity configures Row-Level Security to restrict data visibility for external partners.

### Prepare the Security Dataset

The sample dataset must contain a region identifier.

### Create Security Roles

- [X] Open the semantic model.
- [X] Create a role named `NorthAmericaPartner`.
- [X] Create a role named `EuropePartner`.
- [X] Create a role named `SouthAmericaPartner`.

Configure equivalent filters for the remaining regions.

### Validate Security

- [X] Use **View As**.
- [X] Test the `NorthAmericaPartner` role.
- [X] Test the `EuropePartner` role.
- [X] Test the `SouthAmericaPartner` role.

> In some Fabric experiences, Test as role only appears after at least one role has been defined and saved.

### Expected Result

Each role displays only rows belonging to the assigned region.

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/3aa01f52-3011-4b6a-9bb9-871e7451029c" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/b7ee2daf-f7db-4356-8f6b-3bb8b3c78a12" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/d985c585-39be-45d9-8a32-28d28f4e83f6" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/7888ca46-f708-446c-8add-023bbcdb114c" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/642e9d6c-3cb5-47b3-b83d-4abc1167d4b6" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/e300cf9f-2beb-4a82-beda-be3565a12224" />

---

## Activity 3: Configure Fixed Identity Authentication

This activity configures a shared authentication method between the semantic model and the data source.

### Review Data Source Settings

- [X] Open Semantic Model Settings.
- [X] Navigate to Data Source Credentials.
- [X] Review the configured authentication method.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/12d3532a-31ac-47a3-a586-17c7e127410e" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/90d8ccdd-530a-4b38-a7d7-043a139027d1" />

---

## Activity 4: Create a Power BI App

This activity packages reports into a governed distribution channel for external partners.

### Configure App Content

- [X] Open the workspace.
- [X] Select **Create App**.
- [X] Configure the application name and description.
- [X] Configure branding settings.
- [X] Add the report.

### Configure App Audience

- [X] Create an audience named `External Partners`.
- [X] Add external users or groups.
- [X] Assign report visibility.
- [X] Publish the app.

### Validate the App

- [X] Verify successful publication.
- [X] Verify audience visibility.
- [X] Verify report availability.

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/663911e4-0101-44df-a0ab-be063c34b201" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/f824c8bd-95e4-4b38-b0d9-375c02f5d45e" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/2146e202-461a-4ff2-a17b-140263c44c47" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/4cb3f510-cd09-40ee-b674-207be80034d5" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/4e59ce40-255a-44b2-8e18-c6cc10a0b208" />

### Expected Result

The Power BI App is available for external consumption.

# Media

## Recommended Screenshots

### Environment Setup

- Workspace Overview
- Lakehouse Creation
- Semantic Model Creation
- Report Creation

### Security Configuration

- Row-Level Security Roles
- View As Testing
- Fixed Identity Configuration

### App Publishing

- Power BI App Configuration
- Audience Assignment
- Publish Process

### Validation

- External User Experience
- Regional Data Filtering
- Successful Report Rendering

# Additional Information

## Security Concepts

### Row-Level Security

Row-Level Security restricts data visibility by filtering rows returned to a user or group.

### Fixed Identity

Fixed Identity provides a controlled authentication mechanism between semantic models and underlying data sources.

### Power BI App

Power BI Apps provide a governed and scalable approach for distributing reports and dashboards to internal and external consumers.

## Warnings

- Viewer permissions do not replace Row-Level Security.
- Fixed Identity does not provide row filtering.
- Workspace permissions alone do not protect sensitive data.
- External access must be governed through Microsoft Entra ID B2B and Power BI App audiences.

## Cleanup

- [ ] Remove the Power BI App.
- [ ] Remove external users from the audience.
- [ ] Delete security roles.
- [ ] Delete the semantic model.
- [ ] Delete the report.
- [ ] Delete the Lakehouse.
- [ ] Delete the workspace.

# References

- [Microsoft Fabric Documentation](https://learn.microsoft.com/fabric/)
- https://learn.microsoft.com/power-bi/consumer/end-user-apps
- https://learn.microsoft.com/power-bi/enterprise/service-admin-azure-ad-b2b
- https://learn.microsoft.com/power-bi/enterprise/service-admin-ols
- https://learn.microsoft.com/power-bi/enterprise/service-admin-rls
- https://learn.microsoft.com/power-bi/collaborate-share/service-roles-new-workspaces

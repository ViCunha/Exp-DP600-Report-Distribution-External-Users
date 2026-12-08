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
Lakehouse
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

### Create Workspace Resources

- [X] Open Microsoft Fabric.
- [X] Create a new workspace named `Exp-DP600-Report-Distribution-External-Users`.
- [X] Create a new Lakehouse.
- [X] Upload a sample sales dataset.
- [X] Load the dataset into a Delta table.
- [X] Create a semantic model from the Lakehouse.
- [X] Create a report using the semantic model.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/de77df9b-2bde-446f-b3b6-c1ba57165099" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/1690b2a9-f76b-4aec-836f-19ed02b32335" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/ab856ea6-11c9-4305-a25e-0fba70ca2e97" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/3cd678d9-c3d7-4b42-b030-5cd10a35c602" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/1a91ebad-9f83-46ad-99e5-58dd0a65c481" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/27ee6e8a-d34f-499f-82a4-8feadf9fbb95" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/688feb5b-d796-40a8-84d3-b74685e43329" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e3bbdfea-a846-49cf-82fa-b5cea4a849de" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/97b3e48e-372f-4ada-b716-c9c0e9b9dcb6" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/0336fd46-e2a7-46bf-9b65-a707bb28533e" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/770aada6-d7c2-4862-9b87-8f24a8925faf" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/677397aa-04a6-40a7-b59c-bc5254885d83" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/47135755-0058-4c72-99ad-c3053c054590" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/5091c304-d86a-4776-926c-8eab431f303b" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/5b571245-b4da-4767-ac10-0745e35548fe" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/dea1b5d5-0bc9-4115-bad0-ff1d2fa764cc" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/0e5bc82e-afdb-4488-b043-3894ad3c2f7e" />


### Validate the Environment

- [X] Confirm successful dataset loading.
- [X] Confirm semantic model creation.
- [X] Confirm report rendering.

### Expected Result

The workspace contains:

```text
FabricSecurityLab
│
├── Lakehouse
├── Semantic Model
└── Report
```

---

## Activity 2: Create Regional Security Rules

This activity configures Row-Level Security to restrict data visibility for external partners.

### Prepare the Security Dataset

The sample dataset must contain a region identifier.

### Create Security Roles

- [ ] Open the semantic model.
- [ ] Create a role named `NorthAmericaPartner`.
- [ ] Create a role named `EuropePartner`.
- [ ] Create a role named `SouthAmericaPartner`.

### Configure Row-Level Security

Configure the following filter expression:

```DAX
[Region] = "North America"
```

Configure equivalent filters for the remaining regions.

### Validate Security

- [ ] Use **View As**.
- [ ] Test the `NorthAmericaPartner` role.
- [ ] Test the `EuropePartner` role.
- [ ] Test the `SouthAmericaPartner` role.

### Expected Result

Each role displays only rows belonging to the assigned region.

---

## Activity 3: Configure Fixed Identity Authentication

This activity configures a shared authentication method between the semantic model and the data source.

### Review Data Source Settings

- [X] Open Semantic Model Settings.
- [ ] Navigate to Data Source Credentials.
- [ ] Review the configured authentication method.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/12d3532a-31ac-47a3-a586-17c7e127410e" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/fce203db-b778-4673-a033-86d35b37220c" />

<img width="3839" height="2155" alt="image" src="https://github.com/user-attachments/assets/f2e0c143-8741-4211-bd36-11c5015aa9f0" />


### Configure Fixed Identity

- [ ] Select Fixed Identity.
- [ ] Configure organizational credentials.
- [ ] Save the configuration.

### Validate Authentication

- [ ] Refresh the semantic model.
- [ ] Verify successful authentication.
- [ ] Verify successful data refresh.

### Expected Result

The semantic model accesses the source through a controlled service identity instead of individual user credentials.

### Notes

- Fixed Identity controls source authentication.
- Fixed Identity does not replace Row-Level Security.
- Row-Level Security controls data visibility.
- Fixed Identity controls connectivity to data sources.

---

## Activity 4: Create a Power BI App

This activity packages reports into a governed distribution channel for external partners.

### Configure App Content

- [ ] Open the workspace.
- [ ] Select **Create App**.
- [ ] Configure the application name.
- [ ] Configure branding settings.
- [ ] Add the report.
- [ ] Add the semantic model.
- [ ] Create a navigation menu.

### Configure App Audience

- [ ] Create an audience named `External Partners`.
- [ ] Add external users or groups.
- [ ] Assign report visibility.
- [ ] Publish the app.

### Validate the App

- [ ] Verify successful publication.
- [ ] Verify audience visibility.
- [ ] Verify report availability.

<img width="3839" height="2158" alt="image" src="https://github.com/user-attachments/assets/49e8b414-cc54-4e60-837e-3b34a75397ce" />


### Expected Result

The Power BI App is available for external consumption.

---

## Activity 5: Test External Partner Access

This activity validates security behavior from the perspective of an external user.

### Connect as an External User

- [ ] Open the published Power BI App.
- [ ] Access the report.
- [ ] Confirm application navigation.
- [ ] Confirm report availability.

### Validate Row-Level Security

- [ ] Verify visibility of North America data.
- [ ] Verify hidden Europe data.
- [ ] Verify hidden South America data.

### Expected Result

The external partner can access reports through the Power BI App while viewing only authorized data.

### Validation

- [ ] Confirm visibility only for authorized records.
- [ ] Confirm successful report rendering.
- [ ] Confirm successful application access.

---

## Activity 6: Analyze Security Controls

This activity evaluates how different controls contribute to secure report distribution.

### Review Row-Level Security

- [ ] Analyze role definitions.
- [ ] Analyze filter expressions.
- [ ] Analyze data visibility restrictions.

### Review Fixed Identity

- [ ] Analyze credential management.
- [ ] Analyze refresh behavior.
- [ ] Analyze source authentication.

### Review Power BI App Distribution

- [ ] Analyze audience configuration.
- [ ] Analyze application navigation.
- [ ] Analyze content visibility.

### Validation

- [ ] Confirm secure content distribution.
- [ ] Confirm restricted data visibility.
- [ ] Confirm centralized content management.

### Expected Result

The implementation demonstrates the recommended Microsoft Fabric approach for sharing reports with external partners.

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

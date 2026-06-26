# Azure VM Monitoring and Alerting Solution using Azure Monitor

## Project Overview

This project demonstrates how to monitor an Azure Virtual Machine using Azure Monitor. The solution monitors CPU utilization, creates automated alert rules, sends email notifications through Action Groups, and visualizes VM performance using Azure Metrics.

---

# Project Architecture

```text
Azure Resource Group
        │
        ▼
Azure Virtual Machine
        │
        ▼
Azure Monitor
      │
      ├── Metrics
      ├── Alert Rule
      ├── Action Group
      └── Email Notification
```

---

# Azure Services Used

* Azure Resource Group
* Azure Virtual Machine
* Azure Monitor
* Azure Metrics
* Azure Alert Rules
* Azure Action Groups
* Azure Monitor Agent
* Log Analytics Workspace

---

# Project Implementation

## Step 1: Create Resource Group

Created a Resource Group named **MonitoringRG** to organize all Azure resources used in this project.

### Screenshot

<img width="1913" height="927" alt="image" src="https://github.com/user-attachments/assets/15be6871-c8df-41d9-87f6-5871444c5395" />


---

## Step 2: Create Virtual Machine

Created a Windows Virtual Machine (**vm--1**) in the East Asia region.

Configuration includes:

* Windows Server
* Standard VM Size
* Public IP
* Network Security Group

### Screenshot

<img width="1918" height="935" alt="image" src="https://github.com/user-attachments/assets/bd98b0a5-c0ba-4927-bebe-840fe1589c58" />


---

## Step 3: Configure Azure Monitor

Enabled Azure Monitor to collect VM performance metrics.

Configured monitoring for:

* CPU Percentage
* Network
* Disk
* Performance Metrics

### Screenshot

<img width="1918" height="960" alt="image" src="https://github.com/user-attachments/assets/77f7751e-1fa5-4430-a236-ef352b811ae1" />



---

## Step 4: Create Action Group

Created an Action Group to send email notifications whenever an alert rule is triggered.

Notification Type:

* Email

### Screenshot

<img width="1918" height="901" alt="image" src="https://github.com/user-attachments/assets/6cf2c04a-5238-4df2-ac11-05db0b1e9835" />


---

## Step 5: Create CPU Alert Rule

Configured a Metric Alert Rule.

Configuration:

| Property  | Value              |
| --------- | ------------------ |
| Metric    | Percentage CPU     |
| Condition | Greater than 80%   |
| Severity  | Critical (Sev 0)   |
| Action    | Email Notification |

### Screenshot

<img width="1918" height="872" alt="image" src="https://github.com/user-attachments/assets/bd6de433-cc9f-402a-bdbd-237be8d1bbc7" />



---

## Step 6: Generate High CPU Usage

Connected to the Virtual Machine using Remote Desktop.

Executed the following PowerShell command to generate CPU load.

```powershell
while ($true) {1..10000 | % {[math]::Sqrt($_)}}
```

CPU utilization increased to approximately **96%**.

### Screenshot

<img width="1271" height="708" alt="image" src="https://github.com/user-attachments/assets/b4ec0841-f1fe-499e-b824-9a7b5ef32f97" />


---

## Step 7: Monitor CPU Metrics

Opened Azure Monitor Metrics and verified that CPU utilization increased after running the PowerShell command.

The graph successfully displayed the CPU spike generated during testing.

### Screenshot

<img width="1522" height="693" alt="image" src="https://github.com/user-attachments/assets/3002b97f-5cdd-4b99-aed2-f69f3a0146ee" />


---

## Step 8: Verify Email Notification

After the CPU threshold exceeded 80%, Azure Monitor triggered the alert rule.

The configured Action Group successfully delivered an email notification.

### Screenshot

<img width="1762" height="782" alt="image" src="https://github.com/user-attachments/assets/0f7ca598-47b6-4e2f-85dd-ca999b1b5d0c" />


---

## Step 9: Verify Alert Rule

Verified that the alert rule was successfully created and enabled.

Configuration:

* Status: Enabled
* Severity: Critical
* Signal: Percentage CPU

### Screenshot

<img width="1918" height="927" alt="image" src="https://github.com/user-attachments/assets/549f32b7-c9b8-499f-8ceb-20c5a3494d3b" />


---

## Step 10: Configure Log Analytics Workspace

Created a Log Analytics Workspace and configured Azure Monitor for future log collection and advanced monitoring.

The workspace has been prepared for collecting VM logs and supporting Kusto Query Language (KQL) queries.

### Screenshot

<img width="1918" height="900" alt="image" src="https://github.com/user-attachments/assets/72e3555c-fe00-4da7-9307-36a38cbfcfbe" />


---

# Project Validation

The following tasks were successfully completed.

* Resource Group Creation
* Virtual Machine Deployment
* Azure Monitor Configuration
* Action Group Creation
* CPU Alert Rule Configuration
* CPU Stress Testing
* Azure Metrics Monitoring
* Email Notification
* Log Analytics Workspace Configuration

---

# Challenges Faced

* Azure Monitor metrics required several minutes before displaying CPU utilization.
* Alert history was not immediately visible in the Azure portal.
* Log Analytics onboarding required additional configuration and propagation time.

---

# Skills Demonstrated

* Azure Virtual Machines
* Azure Monitor
* Azure Metrics
* Azure Alert Rules
* Azure Action Groups
* Performance Monitoring
* Infrastructure Monitoring
* Alerting and Notifications
* Troubleshooting

---

# Future Enhancements

* Enable VM Insights.
* Collect and analyze logs using Kusto Query Language (KQL).
* Create Memory Utilization Alerts.
* Configure Disk Usage Alerts.
* Configure Network Traffic Alerts.
* Build Azure Monitor Workbooks.
* Integrate Azure Managed Grafana dashboards.

---

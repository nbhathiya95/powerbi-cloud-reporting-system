# Power BI Cloud Reporting System (End-to-End Automation)

![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-yellow)
![Cloud](https://img.shields.io/badge/Cloud-Automation-blue)
![Analytics](https://img.shields.io/badge/Data-Analytics-success)

## Overview

This project demonstrates an enterprise-level **automated cloud reporting system** integrating Power BI, SharePoint/OneDrive, Excel automation, Outlook email processing, and Microsoft Power Automate workflows.

The system is designed to fully automate the end-to-end reporting pipeline from:
- Incoming email detection
- File validation and processing
- Data transformation in Excel
- Power BI dataset refresh
- Manager approval workflow
- Automated business notification via Teams/Outlook

---

## Business Problem

In traditional reporting environments, daily/weekly reporting required:

- Manual file downloading from email
- Manual Excel updates
- Manual dataset refresh in Power BI
- Manual approval requests via email/chat
- Manual notification to stakeholders

This caused:
- Delays in reporting
- Human errors in data handling
- Inconsistent report versions
- Slow decision-making cycles

---

## Solution

This system automates the entire workflow using Microsoft Power Platform:

- Power Automate for orchestration
- OneDrive for file handling
- Excel Scripts for data transformation
- Power BI Service for analytics refresh
- Teams/Outlook for communication and approval

---

## System Architecture

Incoming Email (Flagged V3)
↓
Power Automate Trigger
↓
Email Filter + Validation (Filter Array)
↓
Condition Check (File validity & keyword match)
↓
Delay (1 min buffer)
↓
OneDrive File Scan
↓
Filter Latest .xlsx File
↓
Delete Old Version
↓
Copy New File
↓
Apply Excel Script (Data Update)
↓
Apply to Each Attachment
↓
Power BI Dataset Refresh
↓
Delay (Refresh Completion Buffer)
↓
Manager Approval Request
↓
Condition Check (Approved / Rejected)
↓
If Approved:
→ Post message to Teams channel / Chat

---

## Power Automate Workflow Breakdown

### 1. Email Trigger (V3 Flag Detection)

The flow starts when an email is received with a specific flag (V3 condition).

- Detects incoming emails
- Filters based on subject/content keywords
- Validates update-related messages

---

### 2. Email Filtering (Filter Array)

- Filters emails based on:
  - File update date
  - Special keywords in subject/body
- Ensures only valid reporting emails proceed

---

### 3. Condition Check

Validates whether:

- Email contains required trigger keyword
- File update condition is true

If TRUE → workflow continues  
If FALSE → flow stops

---

### 4. Delay (1 Minute Buffer)

A short delay ensures:

- File upload completion
- OneDrive synchronization stability

---

### 5. OneDrive File Processing

- Lists files in target folder
- Filters latest `.xlsx` file
- Identifies correct dataset version

---

### 6. File Replacement Logic

- Deletes old report file
- Copies newly received file into system

Ensures only the latest dataset is used.

---

### 7. Attachment Processing Loop

Inside “Apply to Each”:

- Extract email attachments
- Process each file individually
- Ensure all data sources are captured

---

### 8. Excel Script Execution

Runs automated Excel Script to:

- Clean raw data
- Format dataset
- Prepare structured reporting table
- Standardize business metrics

---

### 9. Delay (Processing Buffer)

A 3-minute delay ensures:

- Excel script completion
- File synchronization stability
- Data integrity before refresh

---

### 10. Power BI Dataset Refresh

Triggers Power BI Service to:

- Refresh dataset
- Load latest processed Excel data
- Update dashboards automatically

---

### 11. Delay (Refresh Completion Wait)

Ensures Power BI:

- Completes backend processing
- Updates all visualizations
- Synchronizes cloud dataset

---

### 12. Approval Workflow (Manager Validation)

Uses “Start and Wait for Approval”:

- Sends report validation request to managers
- Waits for approval response
- Captures decision (Approved / Rejected)

---

### 13. Final Condition Check

If:

### Approved:
- Sends automated message to Teams channel / chat group
- Notifies stakeholders that dashboard is updated

### Rejected:
- Stops workflow or triggers review process

---

## Business Impact

- 90% reduction in manual reporting effort
- Fully automated daily reporting pipeline
- Faster decision-making through real-time dashboards
- Elimination of human error in report updates
- Standardized enterprise reporting process
- Automated stakeholder communication

---

## Technologies Used

- Microsoft Power Automate
- Power BI Service
- Excel Online Scripts
- OneDrive for Business
- Outlook Email Integration
- Microsoft Teams
- SharePoint (optional integration)

---

## Key Features

- Email-driven automation pipeline
- Intelligent file filtering system
- Automated Excel transformation
- Scheduled Power BI dataset refresh
- Manager approval workflow integration
- Automated Teams notification system
- End-to-end cloud automation

---

## Folder Structure

powerbi-cloud-reporting-system/
│
├── screenshots/
│ ├── dashboard/
│ ├── power_automate
│ └── datamodel
└── README.md

---
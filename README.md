# Complaint & Service Tracking Platform

## 1. Problem Statement

A medical equipment distributor currently manages customer complaints, service requests, repair updates, and equipment tracking through scattered channels such as email, phone calls, WhatsApp messages, and individual employee follow-ups.

Because the process is manual and distributed across multiple people, the company does not have a reliable way to answer basic operational questions such as:

* Which customer raised the complaint?
* What equipment was shipped by the customer?
* When was the equipment received?
* Who is currently handling it?
* What is the current repair or service status?
* Has the issue been resolved?
* Is the equipment pending diagnosis, repair, approval, dispatch, or customer confirmation?
* How many open complaints are currently active?
* Which complaints are delayed or unresolved?

This creates poor visibility, delays in service, customer dissatisfaction, and difficulty for the company owner or management team to monitor the business.

The company needs a secure web and mobile-based IT solution that centralizes complaint intake, equipment receiving, service workflow tracking, communication history, and management dashboards.

---

## 2. Product Vision

Build a centralized **Complaint, Service, and Equipment Tracking Platform** for a medical equipment distributor.

The platform should allow the distributor’s team to register complaints, track received equipment, assign responsibility, update repair progress, communicate status, and provide management with real-time visibility into all open and closed service cases.

The solution should work across:

* Web application for office/admin/service team
* Mobile application for field/service staff
* Dashboard for owner/management
* Secure backend APIs
* PostgreSQL database
* Cloud deployment on Google Cloud Platform

---

## 3. High-Level Business Objective

The main objective is to replace scattered manual tracking with a structured digital workflow.

The system should help the business:

* Track every complaint from creation to closure
* Track every equipment item received from customer to return dispatch
* Reduce dependency on WhatsApp/email-based informal updates
* Improve accountability by assigning each case to a responsible person
* Improve customer service through timely status updates
* Provide management dashboards for pending, delayed, completed, and escalated cases
* Maintain historical records for audit, warranty, recurring complaints, and service quality analysis

---

## 4. Key Users / Roles

### 4.1 Company Owner / Management

Needs a dashboard to see business-level visibility.

Typical needs:

* Total open complaints
* Complaints by status
* Complaints by customer
* Delayed cases
* Technician workload
* Equipment currently in-house
* Monthly service performance
* Escalated or high-priority complaints

### 4.2 Admin / Back Office Team

Responsible for registering complaints and coordinating operations.

Typical tasks:

* Create complaint ticket
* Add customer details
* Record equipment details
* Record shipping/receiving details
* Assign case to service team
* Update status
* Close complaint

### 4.3 Service Engineer / Technician

Responsible for diagnosis, repair, and technical updates.

Typical tasks:

* View assigned complaints
* Update diagnosis
* Add repair notes
* Add spare parts used
* Upload photos/documents
* Mark equipment as fixed, pending, or not repairable

### 4.4 Customer Support Team

Responsible for communication with customers.

Typical tasks:

* Track customer complaint status
* Call or message customer with updates
* Record communication history
* Notify customer when equipment is ready
* Follow up for approval/payment if needed

### 4.5 Customer / Hospital / Clinic User

Optional future role.

Possible capabilities:

* Raise complaint
* Track service status
* Upload documents/photos
* View repair updates
* Confirm delivery or closure

---

## 5. Proposed Solution

Create a cloud-based complaint and service management system with the following core modules:

1. Complaint Management
2. Equipment Receiving and Tracking
3. Service Workflow Management
4. Assignment and Ownership
5. Status Tracking
6. Customer Communication Log
7. Document and Image Uploads
8. Notifications and Reminders
9. Owner Dashboard
10. Reports and Analytics
11. Role-Based Access Control
12. Audit Trail

The application should be accessible from both web and mobile.

---

## 6. High-Level Workflow

### Step 1: Complaint Registration

A complaint is created when a customer reports an issue through phone, email, WhatsApp, or direct visit.

Details captured:

* Customer name
* Hospital/clinic/company name
* Contact person
* Phone number
* Email
* Equipment type
* Equipment serial number
* Complaint description
* Priority
* Warranty status
* Expected service type

### Step 2: Equipment Shipment / Receiving

When the customer ships equipment to the distributor, the system records:

* Courier name
* Tracking number
* Dispatch date from customer
* Received date
* Received by employee
* Equipment condition on arrival
* Photos at receiving time
* Accessories received
* Missing/damaged parts if any

### Step 3: Case Assignment

The admin assigns the complaint to a technician or service engineer.

Details captured:

* Assigned engineer
* Assignment date
* Expected resolution date
* Priority
* Internal notes

### Step 4: Diagnosis

Technician inspects the equipment and updates:

* Problem found
* Repair required
* Spare parts required
* Estimated cost
* Warranty/non-warranty decision
* Customer approval required or not

### Step 5: Repair / Action

Technician updates repair progress:

* In progress
* Waiting for spare parts
* Waiting for customer approval
* Sent to manufacturer
* Fixed
* Not repairable
* Replacement suggested

### Step 6: Quality Check

After repair, equipment can go through internal verification.

Details captured:

* QC status
* Test result
* Final remarks
* Photos/documents
* Approved for dispatch

### Step 7: Return Dispatch

When equipment is returned to the customer:

* Dispatch date
* Courier partner
* Tracking number
* Dispatched by
* Delivery confirmation
* Customer acknowledgement

### Step 8: Case Closure

The complaint is closed after resolution.

Closure details:

* Final resolution
* Closure date
* Customer confirmation
* Feedback
* Internal remarks

---

## 7. Core Features

## 7.1 Complaint Ticket Management

Every issue should become a unique complaint ticket.

Example ticket ID:

```text
CMP-2026-000123
```

Supported features:

* Create complaint
* Edit complaint
* Assign complaint
* Change priority
* Add comments
* Attach files
* Track status
* Close complaint
* Reopen complaint if needed

Possible complaint statuses:

```text
New
Equipment Awaited
Equipment Received
Assigned
Diagnosis In Progress
Waiting for Customer Approval
Waiting for Spare Parts
Repair In Progress
Sent to Manufacturer
Fixed
Quality Check
Ready for Dispatch
Dispatched
Delivered
Closed
Cancelled
```

---

## 7.2 Equipment Tracking

Each complaint may have one or more equipment items.

Equipment fields:

* Equipment name
* Model number
* Serial number
* Manufacturer
* Customer asset ID
* Warranty status
* Received condition
* Accessories received
* Photos
* Current physical location
* Current owner/handler

This helps answer:

```text
Where is this equipment right now?
Who has it?
What is its current status?
When was it received?
When will it be returned?
```

---

## 7.3 Customer Management

Maintain a master list of customers.

Customer fields:

* Customer name
* Organization name
* Address
* Contact person
* Phone number
* Email
* GST/tax details if required
* Customer type: hospital, clinic, lab, reseller, individual
* Service history

Benefits:

* Avoid duplicate customer entries
* View past complaints
* Identify recurring issues
* Improve service quality

---

## 7.4 Assignment and Responsibility Tracking

Each complaint should have clear ownership.

Features:

* Assign technician
* Reassign technician
* Add internal owner
* Track who updated what
* Escalate delayed cases
* Technician workload dashboard

This solves the problem of “nobody knows who currently has the case.”

---

## 7.5 Communication Log

All customer communication should be recorded inside the complaint.

Supported communication types:

* Phone call
* WhatsApp message
* Email
* In-person update
* Internal note

Fields:

* Date and time
* Communication type
* Person contacted
* Summary
* Next action
* Follow-up date

Future enhancement:

* WhatsApp Business API integration
* Email integration
* Automatic customer status notifications

---

## 7.6 Notifications and Alerts

The system should notify users when action is needed.

Examples:

* New complaint created
* Complaint assigned to technician
* Equipment received
* Case pending for more than X days
* Customer approval pending
* Spare parts pending
* Equipment ready for dispatch
* Complaint overdue
* Complaint closed

Notification channels:

* In-app notification
* Email
* Push notification
* WhatsApp integration in future

Firebase Cloud Messaging can be used for push notifications across web, Android, and iOS apps. FCM supports sending notification and data messages to client apps.

---

## 7.7 Owner / Management Dashboard

The owner should get a real-time dashboard.

Dashboard widgets:

* Total complaints
* Open complaints
* Closed complaints
* Delayed complaints
* Complaints by status
* Complaints by priority
* Complaints by technician
* Equipment currently received but not dispatched
* Average resolution time
* Customer-wise complaint count
* Monthly service trend

Example dashboard KPIs:

```text
Open Complaints: 42
Delayed Complaints: 8
Equipment Received: 25
Waiting for Spare Parts: 6
Ready for Dispatch: 4
Closed This Month: 78
Average Resolution Time: 3.8 days
```

---

## 7.8 Reports

Useful reports:

* Complaint aging report
* Technician performance report
* Customer complaint history
* Equipment service history
* Warranty vs non-warranty report
* Pending approval report
* Pending spare parts report
* Monthly closure report
* SLA breach report

Reports can be exported as:

* CSV
* Excel
* PDF

---

## 7.9 File and Image Uploads

The system should support uploading:

* Equipment photos
* Courier receipt
* Delivery challan
* Repair report
* Service estimate
* Customer approval document
* Invoice
* Warranty document

On GCP, these can be stored in Cloud Storage, while only file metadata and URLs are stored in PostgreSQL.

---

## 7.10 Audit Trail

Every important action should be recorded.

Examples:

* Complaint created by whom
* Status changed by whom
* Assignment changed by whom
* Comment added by whom
* File uploaded by whom
* Complaint closed by whom

This improves accountability and traceability.

---

# 8. Suggested Tech Stack

## 8.1 Frontend Web Application

Recommended:

```text
React.js / Next.js
TypeScript
Tailwind CSS or Material UI
```

Purpose:

* Admin dashboard
* Owner dashboard
* Complaint management
* Equipment tracking
* Reports
* User management

Next.js can be useful if you want routing, server-side rendering, better structure, and future scalability.

---

## 8.2 Mobile Application

Recommended options:

```text
React Native
or
Flutter
```

Since you are already considering React, React Native is a natural choice.

Mobile app users:

* Service engineers
* Field staff
* Admins who need quick updates
* Future customer app

Mobile features:

* View assigned complaints
* Update status
* Upload photos
* Add repair notes
* Receive push notifications
* Scan QR/barcode in future

---

## 8.3 Backend API

Recommended:

```text
Node.js
Express.js or NestJS
TypeScript
```

For a serious business application, NestJS is a strong option because it gives a clean modular architecture.

Backend responsibilities:

* Authentication
* Authorization
* Complaint APIs
* Equipment APIs
* Customer APIs
* Assignment APIs
* Notification APIs
* File upload APIs
* Dashboard APIs
* Reporting APIs
* Audit logging

---

## 8.4 Database

Recommended:

```text
PostgreSQL on Google Cloud SQL
```

Cloud SQL for PostgreSQL is a fully managed relational database service on Google Cloud, so Google manages database maintenance, administration, and infrastructure operations.

Why PostgreSQL fits this use case:

* Strong relational data model
* Good for structured business workflows
* Supports transactions
* Good reporting support
* Works well with Node.js
* Mature ecosystem
* Easier to query complaint, customer, equipment, and status history

Cloud SQL also supports high availability configurations for production workloads.

---

## 8.5 Hosting / Deployment on GCP

Recommended GCP stack:

```text
Frontend Web: Firebase Hosting or Cloud Run
Backend API: Cloud Run
Database: Cloud SQL for PostgreSQL
File Storage: Cloud Storage
Authentication: Firebase Auth or Identity Platform
Push Notifications: Firebase Cloud Messaging
Secrets: Secret Manager
Logs: Cloud Logging
Monitoring: Cloud Monitoring
CI/CD: Cloud Build or GitHub Actions
```

Cloud Run is a good fit for the Node.js backend because it runs containerized applications on Google-managed infrastructure and supports scalable web applications and APIs.

Cloud Run can connect to Cloud SQL for PostgreSQL, which fits this architecture well.

Firebase Hosting is also suitable for hosting static or single-page web apps and can be paired with Cloud Run for backend APIs.

---

# 9. High-Level GCP Architecture

```text
Users
  |
  |-- Web App: React / Next.js
  |-- Mobile App: React Native
  |
  v
API Gateway / HTTPS Load Balancer
  |
  v
Cloud Run - Node.js Backend API
  |
  |-- Cloud SQL PostgreSQL
  |-- Cloud Storage
  |-- Secret Manager
  |-- Firebase Cloud Messaging
  |-- Cloud Logging
  |-- Cloud Monitoring
```

---

## 10. Suggested Application Architecture

## 10.1 Frontend

```text
apps/
  web/
    React or Next.js application
  mobile/
    React Native application
```

## 10.2 Backend

```text
services/
  api/
    src/
      modules/
        auth/
        customers/
        complaints/
        equipment/
        assignments/
        service-updates/
        notifications/
        reports/
        files/
        audit/
```

## 10.3 Database

```text
PostgreSQL
  customers
  users
  roles
  complaints
  equipment
  complaint_status_history
  assignments
  service_updates
  communication_logs
  attachments
  notifications
  audit_logs
```

---

# 11. Suggested Database Entities

## 11.1 Users

Stores system users.

Fields:

```text
id
name
email
phone
role
status
created_at
updated_at
```

---

## 11.2 Customers

Stores customer details.

Fields:

```text
id
customer_name
organization_name
contact_person
phone
email
address
customer_type
created_at
updated_at
```

---

## 11.3 Complaints

Stores complaint tickets.

Fields:

```text
id
complaint_number
customer_id
title
description
priority
status
source
created_by
assigned_to
expected_resolution_date
closed_at
created_at
updated_at
```

---

## 11.4 Equipment

Stores equipment linked to complaints.

Fields:

```text
id
complaint_id
equipment_name
manufacturer
model_number
serial_number
warranty_status
received_date
received_by
current_location
condition_on_receipt
dispatch_date
delivery_status
created_at
updated_at
```

---

## 11.5 Service Updates

Stores repair progress.

Fields:

```text
id
complaint_id
updated_by
status
diagnosis
repair_notes
spare_parts_required
customer_approval_required
estimated_cost
created_at
```

---

## 11.6 Communication Logs

Stores customer communication.

Fields:

```text
id
complaint_id
communication_type
contact_person
summary
next_follow_up_date
created_by
created_at
```

---

## 11.7 Attachments

Stores uploaded file metadata.

Fields:

```text
id
complaint_id
file_name
file_type
file_url
uploaded_by
created_at
```

---

## 11.8 Audit Logs

Stores system activity.

Fields:

```text
id
entity_type
entity_id
action
old_value
new_value
performed_by
created_at
```

---

# 12. Security Considerations

Security is important because the system may contain customer details, equipment details, service records, and business-sensitive data.

## 12.1 Authentication

Options:

```text
Firebase Authentication
or
Google Cloud Identity Platform
```

Supported login methods:

* Email/password
* Google login
* OTP login in future
* SSO in future if required

---

## 12.2 Authorization

Implement role-based access control.

Example roles:

```text
OWNER
ADMIN
SERVICE_MANAGER
TECHNICIAN
CUSTOMER_SUPPORT
CUSTOMER
```

Example access rules:

* Owner can see all dashboards and reports
* Admin can create and assign complaints
* Technician can see assigned complaints
* Customer support can update communication logs
* Customer can only see their own complaints

---

## 12.3 Database Security

Recommended:

* Use Cloud SQL private IP where possible
* Do not expose database publicly
* Store database credentials in Secret Manager
* Use least-privilege IAM
* Enable automated backups
* Enable high availability for production
* Use SSL/TLS where required
* Maintain audit logs

Cloud SQL backups are incremental and can help restore lost data; backups are encrypted by default using Google-managed keys or customer-managed encryption keys.

Google Cloud also supports private IP connectivity for Cloud SQL, which is preferred for keeping database access internal to the cloud network.

---

## 12.4 Application Security

Recommended:

* HTTPS only
* JWT-based authentication
* API authorization middleware
* Input validation
* Rate limiting
* Audit logging
* File upload validation
* Virus scanning for uploaded files in future
* Separate dev, staging, and production environments
* Secure CORS configuration
* Error handling without exposing internal details

---

# 13. Suggested MVP Scope

The first version should focus on solving the main tracing and tracking problem.

## MVP Features

```text
1. Login and role-based access
2. Customer management
3. Complaint creation
4. Equipment receiving entry
5. Complaint assignment
6. Status updates
7. Service notes
8. File/photo upload
9. Communication log
10. Owner dashboard
11. Basic reports
12. Audit history
```

---

## 14. Phase 2 Features

After MVP is stable, add:

```text
1. Mobile app for technicians
2. Push notifications
3. Customer portal
4. WhatsApp Business API integration
5. Email integration
6. QR code / barcode scanning
7. SLA tracking
8. Spare parts inventory
9. Invoice/payment integration
10. Advanced analytics
```

---

## 15. Phase 3 Features

Advanced features:

```text
1. AI-based complaint categorization
2. Auto-suggest diagnosis based on past cases
3. Predict delayed complaints
4. Customer satisfaction scoring
5. Manufacturer integration
6. AMC / contract management
7. Warranty expiry alerts
8. Preventive maintenance scheduling
```

---

# 16. Recommended MVP Screens

## Web Application Screens

```text
Login
Dashboard
Customers
Create Complaint
Complaint List
Complaint Details
Equipment Receiving
Assignment
Service Updates
Communication Log
Reports
User Management
Settings
```

## Mobile Application Screens

```text
Login
My Assigned Complaints
Complaint Details
Update Status
Upload Photo
Add Repair Note
Notifications
Profile
```

---

# 17. Example Complaint Lifecycle

```text
New
  ↓
Equipment Awaited
  ↓
Equipment Received
  ↓
Assigned to Technician
  ↓
Diagnosis In Progress
  ↓
Waiting for Approval / Spare Parts
  ↓
Repair In Progress
  ↓
Fixed
  ↓
Quality Check
  ↓
Ready for Dispatch
  ↓
Dispatched
  ↓
Delivered
  ↓
Closed
```

---

# 18. Business Benefits

The solution will help the distributor:

* Reduce manual follow-ups
* Improve complaint visibility
* Improve accountability
* Reduce customer escalations
* Track equipment movement clearly
* Improve service turnaround time
* Maintain complete service history
* Make owner-level monitoring easier
* Support future customer self-service
* Build a scalable digital service process

---

# 19. Suggested Implementation Approach

## Step 1: Discovery

Understand the current manual process.

Activities:

* Identify current complaint sources
* Understand who receives equipment
* Understand service workflow
* Identify key statuses
* Identify reports owner wants
* Identify user roles

## Step 2: MVP Design

Create:

* User journeys
* Wireframes
* Database design
* API design
* Role matrix
* Status workflow

## Step 3: Build MVP

Develop:

* Backend APIs
* Web dashboard
* Complaint module
* Equipment module
* Assignment module
* File upload
* Basic reports

## Step 4: Pilot

Use the system internally with a small team.

Validate:

* Complaint creation
* Equipment tracking
* Status accuracy
* Dashboard usefulness
* Technician updates
* Owner reporting

## Step 5: Production Rollout

Roll out to all users.

Include:

* Training
* Data migration if needed
* User onboarding
* Monitoring
* Backup configuration
* Support process

---

# 20. Recommended Final Tech Stack

```text
Frontend Web:
React.js or Next.js + TypeScript

Mobile:
React Native + TypeScript

Backend:
Node.js + NestJS or Express.js

Database:
PostgreSQL on Google Cloud SQL

File Storage:
Google Cloud Storage

Authentication:
Firebase Auth or Google Cloud Identity Platform

Notifications:
Firebase Cloud Messaging

Backend Hosting:
Google Cloud Run

Frontend Hosting:
Firebase Hosting or Cloud Run

Secrets:
Google Secret Manager

Logging:
Google Cloud Logging

Monitoring:
Google Cloud Monitoring

CI/CD:
GitHub Actions or Google Cloud Build
```

---

# 21. One-Line Product Summary

A secure web and mobile platform for medical equipment distributors to manage customer complaints, track received equipment, assign service responsibility, monitor repair progress, and provide management with real-time operational visibility.

---

# 22. Suggested Product Name Ideas

```text
MediTrack Service
EquipCare Tracker
ServiceTrace
MedEquip CRM
ComplaintCare
RepairFlow
Equip360
```

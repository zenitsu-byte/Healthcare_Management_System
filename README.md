# Healthcare Management System

## Overview
A comprehensive digital system to manage patient records, appointments, billing, and doctor-patient communication efficiently.

## Features
- ✓ Patient Record Management (Add, Update, Delete, View)
- ✓ Doctor Management with Specialization
- ✓ Appointment Scheduling System
- ✓ Billing & Payment Tracking
- ✓ Doctor-Patient Communication System
- ✓ JDBC Database Connectivity

## Technology Stack
- **Language**: Java (Core Java & OOP)
- **Database**: MySQL
- **Driver**: MySQL JDBC Connector
- **Architecture**: DAO Pattern with Models

## Project Structure
healthcare-management-system/
├── src/
│   └── com/healthcare/
│       ├── models/ (Patient, Doctor, Appointment, Billing, Message)
│       ├── database/ (DatabaseConnection)
│       ├── dao/ (Data Access Objects)
│       ├── ui/ (User Interface)
│       └── main/ (Main.java)
├── database/
│   └── schema.sql (Database schema)
└── README.md

## Database Setup
1. Install MySQL
2. Import schema: `mysql -u root -p < database/schema.sql`
3. Update credentials in `DatabaseConnection.java`

## How to Run
1. Compile: `javac -d bin src/com/healthcare/*/*.java`
2. Run: `java -cp bin com.healthcare.main.Main`

## Module Details

### Patient Management
- Add new patient records
- View patient medical history
- Update patient information
- Delete patient records

### Doctor Management
- Add doctor with specialization
- Update availability status
- Search doctors by specialization

### Appointment System
- Schedule appointments
- View appointment history
- Update appointment status
- Track reason for visit

### Billing System
- Generate bills for appointments
- Track payment status
- View billing history

### Communication System
- Send messages between doctor and patient
- Track message read status
- View communication history

## Team Members
- Shikhar Raj (24SCSE1180725)
## Team Members
- Tanishq Chauhan (24SCSE1180658)
## Team Members
- Paritosh Kumar (24scse1330050)


## Deadline
Review 1: 25 Nov 2025, 11:59 PM

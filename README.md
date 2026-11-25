# Healthcare-Management-System
A C++ Healthcare Management System implementing binary file processing, fixed-length records, primary and secondary indexing, AVAIL LIST management, and a query engine for managing doctors and appointments.

# Healthcare Management System

A C++-based healthcare management system that stores doctor and appointment records in binary files using fixed-length records, primary and secondary indexing, and an AVAIL list for efficient record management.

This project simulates a lightweight database engine for healthcare data and demonstrates core data-structure concepts such as indexing, file organization, and record retrieval.

## Features

- Doctor record management
  - Add, display, update, and delete doctors
  - Supports doctor ID, name, specialty, and address

- Appointment record management
  - Add, display, update, and delete appointments
  - Tracks appointment date, ID, and assigned doctor ID

- Efficient storage model
  - Fixed-length binary records
  - Primary indexing for quick lookup by record ID
  - Secondary indexing for queries by name, specialty, and doctor mapping

- File management utilities
  - Record initialization and persistence
  - AVAIL list handling for deleted record reuse

- Query support
  - Data retrieval using indexed lookup mechanisms
  ## Run a query

Choose **Run Query** from the main menu. Queries support a single selected field or `*`, equality conditions, and multiple conditions joined with `AND`. Field and keyword capitalization is flexible.

```sql
SELECT * FROM Doctors WHERE Specialty = 'Cardiology' AND Name = 'Jane Smith'
SELECT AppointmentDate FROM Appointments WHERE DoctorID = 'D001'
SELECT * FROM Doctors
```

Doctor fields are `DoctorID`, `Name`/`DoctorName`, `Specialty`, and `Address`. Appointment fields are `AppointmentID`, `Date`/`AppointmentDate`, and `DoctorID`. Unindexed fields are searched by scanning the data file.


## Project Structure

```text
Healthcare-Management-System/
├── Appointment/
│   ├── Appointment.h
│   ├── AppointmentManager.h
│   └── AppointmentManager.cpp
├── Doctors/
│   ├── doctor.h
│   ├── doctor.cpp
│   ├── doctorStorage.h
│   ├── doctorStorage.cpp
│   ├── doctorManager.h
│   └── doctorManager.cpp
├── FileManagement/
│   ├── fileManager.h
│   └── fileManager.cpp
├── PrimaryIndex/
│   ├── PrimaryIndex.h
│   └── PrimaryIndex.cpp
├── SecondaryIndex/
│   ├── secondaryIndex.h
│   ├── secondaryIndex.cpp
│   ├── secondaryIndexManager.h
│   ├── secondaryIndexManager.cpp
│   └── README.md
├── Tests/
│   ├── testDoctor.cpp
│   ├── testManager.cpp
│   └── testSecondaryIndex.cpp
├── Data/
│   └── runtime data files created at execution
├── main.cpp
├── README.md
├── .gitignore
└── LICENSE (if present)


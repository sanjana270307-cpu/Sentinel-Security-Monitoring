# SENTINEL — Security Operations & Threat Monitoring Platform

**A Python-based security monitoring application for authentication activity analysis, suspicious login detection, and security alert management.**

<p align="center">
  <strong>Python | CustomTkinter | MySQL | bcrypt</strong>
</p>

---

## Overview

SENTINEL is a desktop-based Security Operations and Threat Monitoring Platform designed to monitor authentication activities, identify suspicious login patterns, and provide security visibility through a centralized dashboard.

Authentication systems are common targets for attacks such as brute-force attempts and credential abuse. Monitoring login activity can help identify unusual behaviour before it develops into a more serious security incident.

SENTINEL addresses this problem by recording authentication events, applying rule-based detection techniques, generating security alerts, and maintaining audit records.

The project is developed as a practical exploration of authentication security, threat detection, database integration, and security operations workflows.

## Key Features

### 1. Authentication and Access Management
- User registration and login.
- Secure password hashing using bcrypt.
- Separate Administrator and Analyst interfaces.
- Automatic account lockout after five consecutive failed password attempts.
- Temporary account lockout for five minutes.
- Authentication event logging.

### 2. Security Monitoring Dashboard
- Overview of registered users.
- Login activity statistics.
- Active security alerts.
- Detected threats.
- Recent security activity.

### 3. Threat Detection

SENTINEL implements rule-based detection mechanisms to identify suspicious authentication patterns.

| Detection Rule | Description |
|---|---|
| Brute-force Detection | Identifies five or more failed login attempts within a five-minute window. |
| Suspicious Login Detection | Identifies a successful login preceded by five or more failed attempts within the previous ten minutes. |

### 4. Security Alert Management
- Generates alerts for detected suspicious activity.
- Supports severity levels: Low, Medium, High, and Critical.
- Tracks alert statuses: New, Investigating, Resolved, and Dismissed.

### 5. Login Activity Monitoring
- Records successful and unsuccessful login attempts.
- Maintains authentication event history.
- Provides visibility into login activity.

### 6. Audit Logging
- Records important application security actions.
- Maintains an audit trail for administrative and authentication activities.
- Supports accountability and activity review.

### 7. User Management
- Administrator access to user management.
- Separate Administrator and Analyst interfaces.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application and detection logic |
| CustomTkinter | Desktop graphical user interface |
| Tkinter | GUI components |
| MySQL | Relational database and persistent storage |
| bcrypt | Password hashing |
| mysql-connector-python | Python–MySQL connectivity |
| python-dotenv | Environment variable management |
| Git and GitHub | Version control and project hosting |

## System Architecture

SENTINEL follows a modular architecture that separates the user interface, application services, database connectivity, and detection logic.

```text
                  SENTINEL APPLICATION
                           |
                    User Interface
                    (CustomTkinter)
                           |
                    Service Layer
                           |
          +----------------+----------------+
          |                |                |
     Authentication    Dashboard       Activity &
        Service         Service       Alert Services
          |                |                |
          +----------------+----------------+
                           |
                    MySQL Database
                           |
                 Authentication Events
                           |
                    Detection Engine
                           |
              +------------+------------+
              |                         |
        Brute-force Detection    Suspicious Login
                                     Detection
              |                         |
              +------------+------------+
                           |
                    Security Alerts
```

## Project Structure

```text
Sentinel/
│
├── database/
│   └── connection.py
│
├── detection/
│   ├── brute_force_detector.py
│   ├── suspicious_login_detector.py
│   └── run_detection.py
│
├── services/
│   ├── auth_service.py
│   ├── dashboard_service.py
│   ├── activity_service.py
│   ├── alert_service.py
│   ├── audit_service.py
│   ├── login_log_service.py
│   └── user_service.py
│
├── tests/
│   ├── test_alert.py
│   ├── test_audit_service.py
│   ├── test_auth_service.py
│   ├── test_backend_integration.py
│   ├── test_brute_force_detector.py
│   ├── test_connection.py
│   ├── test_delete_alert.py
│   ├── test_get_alerts.py
│   ├── test_login.py
│   ├── test_login_log.py
│   ├── test_registration.py
│   ├── test_suspicious_login_detector.py
│   └── test_update_alert.py
│
├── ui/
│   ├── app.py
│   ├── login_view.py
│   ├── dashboard_view.py
│   ├── alerts_view.py
│   ├── login_activity_view.py
│   ├── audit_logs_view.py
│   ├── user_management_view.py
│   └── threat_detection_view.py
│
├── .env.example
├── .gitignore
├── main.py
├── requirements.txt
└── README.md
```

## Installation and Setup

### Prerequisites

Make sure the following are installed:

- Python 3.10 or later
- MySQL Server
- Git

### 1. Clone the repository

```bash
git clone https://github.com/sanjana270307-cpu/Sentinel-Security-Monitoring.git
```

### 2. Navigate to the project directory

```bash
cd Sentinel-Security-Monitoring
```

### 3. Create a virtual environment

```bash
python3 -m venv .venv
```

Activate it:

**macOS / Linux**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the database

Ensure that your MySQL server is running.

Create the Sentinel database and the required tables using the database schema.

Create a `.env` file in the project root using `.env.example` as a reference.

Configure your database credentials:

```env
DB_HOST=localhost
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_NAME=your_database_name
```

Replace the example values with your actual MySQL configuration.

**Security note:** Never upload your actual `.env` file, database credentials, or other sensitive configuration to GitHub.

### 6. Run the application

From the project root, execute:

```bash
python3 -m ui.app
```

## Detection Methodology

SENTINEL currently uses rule-based detection rather than machine learning.

### Brute-force Detection

The detection engine examines failed authentication events within a defined time window. When five or more failed attempts are identified within five minutes, a high-severity security alert can be generated.

### Suspicious Login Detection

The engine examines authentication history to identify a successful login preceded by repeated failed attempts.

This behaviour may indicate potentially compromised credentials or successful credential guessing.

Detection rules include duplicate-alert checks to reduce repeated active alerts for the same detection condition.

## Testing

SENTINEL includes a test suite covering important application components, including:

- Authentication and registration.
- Database connectivity.
- Login activity logging.
- Brute-force detection.
- Suspicious login detection.
- Security alert operations.
- Audit logging.
- Backend integration.

Run the tests from the project root:

```bash
python -m pytest
```

Database-dependent tests may require a running MySQL server and a correctly configured `.env` file.

## Security Considerations and Limitations

SENTINEL is an educational and prototype security monitoring application.

Current scope and limitations:

- Monitoring is focused on authentication activity.
- Detection is based on predefined rules.
- Alerts indicate suspicious behaviour, not confirmed account compromise.
- Enterprise-scale log ingestion is not currently supported.
- Network traffic inspection and endpoint monitoring are outside the current scope.
- Multi-factor authentication and production-grade deployment hardening are not currently implemented.
- Application interface role separation should not be treated as a substitute for comprehensive backend authorization enforcement.

## Future Enhancements

Potential areas for further development include:

- Stronger backend role-based authorization.
- Multi-factor authentication.
- IP address and geographic anomaly analysis.
- Real-time monitoring and notification mechanisms.
- Additional authentication attack detection rules.
- Threat intelligence integration.
- Machine learning-assisted anomaly detection.
- Enhanced security reporting and visualization.

## Learning Outcomes

This project provides practical experience in:

- Secure authentication design.
- Password hashing and credential protection.
- SQL database integration.
- Authentication event monitoring.
- Rule-based threat detection.
- Security alert generation and management.
- Audit logging.
- Modular Python application development.
- Desktop GUI development.

## Contributors

Developed as a collaborative academic project by:

- **Sanjana V**
- **Kuricheti Nischal Venkat Sai Teja**
- **Sumit Mallick**

**Specialisation:** Cyber Security
**Department:** Computing Technologies

---

## Project Status

SENTINEL is an ongoing academic project. Its current implementation focuses on authentication security monitoring and rule-based threat detection, with further improvements planned.

**Repository:** [Sentinel — Security Monitoring](https://github.com/sanjana270307-cpu/Sentinel-Security-Monitoring)

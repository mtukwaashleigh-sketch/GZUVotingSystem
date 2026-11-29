Backend

The backend provides the API and server-side functionality for the GZU Election Management System. It connects the Android application to the database and blockchain components.

Technologies

- Python
- FastAPI
- SQLAlchemy
- PostgreSQL
- Web3.py

Main Responsibilities

- Handles communication between the mobile application and server.
- Manages election-related data and database operations.
- Supports authentication and administrative functions.
- Connects to the blockchain component for vote recording and auditing.
- Supports verification and inspection of voting records.

Key Files

File| Purpose
"main.py"| Main API application
"models.py"| Database models
"database.py"| Database connection and configuration
"blockchain.py"| Blockchain integration
"admin_auth.py"| Administrative authentication
"audit_blockchain.py"| Blockchain audit utilities
"audit_database.py"| Database audit utilities
"requirements.txt"| Python dependencies

Demonstration Data

The project includes a fictional identity roster for development and testing. It is not an official Great Zimbabwe University student register.

Project Context

This backend forms part of an academic dissertation project. It is intended for development, testing and demonstration, not for conducting official university elections.
System Architecture

Overview

The GZU Election Management System is organised into three main components: an Android mobile application, a Python backend and a blockchain component.

Each component has a specific role and works with the others to support the election management process.

Main Components

1. Android Application

Technologies: Kotlin, Jetpack Compose, Retrofit

The Android application provides the user interface. It allows users to interact with election-related features and communicates with the backend through API requests.

2. Backend

Technologies: Python, FastAPI, SQLAlchemy, PostgreSQL, Web3.py

The backend handles application logic, API requests, authentication and database operations. It also provides the connection between the application and the blockchain component.

3. Blockchain

Technologies: Solidity, Hardhat, Web3.py

The blockchain component contains the smart contracts used for blockchain-based vote recording. The backend communicates with the smart contracts through Web3.py.

How the Components Work Together

1. Users interact with the system through the Android application.
2. The application communicates with the backend API.
3. The backend processes requests and manages the relevant database operations.
4. The backend communicates with the blockchain component when blockchain-related operations are required.
5. Election information and results are made available through the application.

Architecture Summary

The system separates the mobile interface, backend processing, database management and blockchain functionality into distinct components. This modular structure makes the project easier to understand, maintain and develop.

Project Context

This architecture describes an academic dissertation project developed at Great Zimbabwe University. It is intended for development, testing and demonstration purposes.
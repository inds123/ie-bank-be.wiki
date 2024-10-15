Requirements & Design Document

Introduction

This document outlines the requirements, design, and development plan for the IE Bank backend application. The backend serves as the core API to handle CRUD operations for account management, including the addition of a new "country" field to improve the system's usability and data accuracy. This backend will be integrated with a PostgreSQL database and deployed on Azure for UAT and production environments using GitHub Actions.


General System Description

The backend of IE Bank provides a RESTful API interface that supports CRUD operations for accounts. It interacts with a PostgreSQL database for data persistence and allows the web application to perform actions such as:

Create an account with fields: name, balance, and country.
Retrieve a list of accounts.
Update account details, including the country field.
Delete an account by ID.
This system supports scalability, security, and high availability for production use.

System Context

The backend API is the bridge between the IE Bank website (front end) and the PostgreSQL database. Users interact with the frontend, which sends requests to the backend API. The backend processes these requests and communicates with the database to store or retrieve the necessary information.

Assumptions

Public access to the database is temporarily enabled for UAT testing.
The PostgreSQL server will have automatic backups configured.
UAT and production environments will mirror each other in configuration for smoother deployments.
Azure Web App will be used for hosting the backend service.
Constraints
Deployment to UAT and Production must follow GitHub’s branch protection rules.
The PostgreSQL instance must comply with cost limitations and resource policies set by the course requirements.
Some functionality may require adjustment to match UAT standards before final production deployment.
Software Requirements
Functional Requirements
Home Page Endpoint:
A home page must display a welcome message when users access the root URL (/).

Account Management API:

POST /accounts: Create a new account with the fields: name, balance, and country.
GET /accounts: Retrieve all existing accounts.
GET /accounts/[account_id]: Retrieve a specific account by its ID.
PUT /accounts/[account_id]: Update the details of an account.
DELETE /accounts/[account_id]: Delete an account by its ID.

Non-functional Requirements
Performance: All API responses must be processed within 500ms.
Scalability: The backend must support at least 100 concurrent connections.
Security: HTTPS must be used for all communication between the front end and backend.
Security
Environment variables are used to manage sensitive data like database credentials.
Database access is restricted to trusted services through firewall rules.


Availability and Reliability

Ensure 99.9% uptime during UAT and production phases.
All deployments must be automated through GitHub Actions to avoid manual intervention.
Recoverability
Configure daily backups on the PostgreSQL server to ensure data recovery.
Business Continuity
UAT and Production environments must be identical to ensure smooth failover if one environment goes down.


Cost Management

Utilize Azure monitoring tools to track the resource usage and cost.
System Maintenance and Support
Maintenance windows will be defined for each environment to ensure smooth updates with minimal disruption.
Software Modelling
Use Case and Sequential Model
Use Case:

User creates an account: The user provides account details, including a new "country" field.
User views accounts: The user retrieves all accounts or a specific account using the API.
Sequence Model:

User sends a POST request to /accounts.
The backend validates the input and stores the data in the database.
The user receives a confirmation response.
Entity Relationship Diagram (ERD)
Entities:

Account:
id (Primary Key)
name
balance
country
Data Flow Diagram (DFD)
User → Web App → Backend API → Database (for data storage)
Backend API ↔ Database (for data retrieval or update)

Design

Infrastructure Architecture Design

Database: PostgreSQL on Azure with UAT and Production instances.
Backend Hosting: Azure Web App.
CI/CD: Automated deployments using GitHub Actions.
GUI Mockups
Since this is a backend system, the focus will be on API testing. However, the frontend web application will show account information based on the API responses.

Environments Design

Development: Local environment for development and initial testing.
UAT: Azure environment for testing by stakeholders.
Production: Final environment where the backend will go live.

Release Strategy

GitHub Feature Workflow:
All new features are developed in feature branches.
Once complete, feature branches are merged into develop.
Pull requests are used to merge from develop to main.
Deployments to UAT are triggered by merges into develop.
Production deployment happens on merges into main.

Software Quality Assurance (SQA)

Test Plan

Unit Tests: Validate individual functions, such as account creation and retrieval.
Functional Tests: Test end-to-end functionality of CRUD operations.
Integration Tests: Ensure seamless communication between the backend and PostgreSQL database.
User Acceptance Testing (UAT): Validate that the system meets stakeholder expectations.

Conclusion

This backend system for IE Bank provides robust CRUD functionality for managing accounts. With the addition of a "country" field, the system enhances usability and ensures better data handling. Deployment to UAT ensures that stakeholders can test the application before it goes live in production. GitHub Actions automate the deployment process to UAT and production, following best DevOps practices.
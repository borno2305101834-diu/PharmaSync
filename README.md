# PharmaSync : Offline-First Inventory and Point of Sale for Pharmacy Chains

## Information ##
Student Name: Umme Ammar Jannati Borno

Student ID: 0242310005101834

Category:  Spring Boot Multi-Module Project

Course Code: CSE444

Course Title:Software Architecture and Design Patterns

Section: 64_K

## Project Overview ##

PharmaSync is an offline-first inventory management and Point of Sale (POS) system designed for pharmacy chains. It aims to support pharmacy branch operations during network interruptions while maintaining medicine batch tracking, expiry-aware stock allocation, and synchronization with a central Head Office.

## Purpose ##

The purpose of PharmaSync is to improve pharmacy inventory and sales management through an offline-first architecture. It is designed to reduce dependency on continuous internet connectivity, manage medicine batches and expiry dates, and synchronize branch operations with the central Head Office.

## Technologies Used ##

**Programming Language:** Java 21

**Framework:** Spring Boot 4.0

**Build Tool:** Apache Maven

**Frontend:**  HTML, CSS, Thymeleaf, Spring MVC

**Backend:** Spring Boot REST APIs

**Database:** H2 Database, PostgreSQL

**Security:** Spring Security

**API Documentation:** Springdoc OpenAPI


## Features ##

Offline-First Branch POS: Supports local sales operations using branch-level storage.

Medicine Catalogue Management: Manages medicine information, pack hierarchy, and prescription requirements.

FEFO-Based Stock Allocation: Prioritizes medicine batches with earlier expiry dates.

Batch and Expiry Tracking: Maintains batch-level stock and medicine status.

Prescription Validation: Supports prescription verification for prescription-only medicines.

Outbox-Based Synchronization: Stores branch operations locally for later synchronization.

Duplicate Operation Detection: Uses operation IDs to prevent duplicate processing.

Conflict Detection: Identifies selected synchronization conflicts.

Recall Management: Supports medicine batch recall handling.

Multi-Module Architecture: Separates shared domain logic, Branch POS, and Head Office services.

## System Architecture ##

PharmaSync follows a multi-module architecture consisting of three main modules:

Shared Domain: Contains common business logic, domain models, strategies, and interfaces.

Branch POS: Handles branch-level sales, local database operations, and synchronization.

Head Office: Manages centralized catalogue data, branch synchronization, and conflict handling.

## Project Structure ##

plan.md
PharmaSync/
├── shared-domain/
├── head-office/
├── branch-pos/
├── pom.xml
└── README.md
|__error.md
|__memory.md
|__agent.md

## Future Improvements ##

Complete return, stock transfer, and stock-count workflows.

Integrate physical barcode scanners and receipt printers.

Improve synchronization monitoring and conflict resolution.

Perform extended offline operation and performance testing.

Enhance reporting and analytics features.

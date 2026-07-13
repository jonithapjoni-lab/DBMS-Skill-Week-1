# E-Commerce Order Management Database System

## Project Overview

This project focuses on analyzing and designing a database system for managing e-commerce operations. The system supports customer management, product management, inventory tracking, order processing, payment tracking, shipment management, and customer reviews.

## Week 1 Deliverables

* Requirement Analysis Report
* Business Requirement Document
* Software Requirement Specification (SRS)

## Core Entities

1. Customer
2. Category
3. Product
4. Supplier
5. Order
6. Order Details
7. Payment
8. Shipment
9. Review

## Project Objectives

* Centralized data management
* Reduced data redundancy
* Improved operational efficiency
* Accurate inventory tracking
* Effective order processing

## Repository Structure

Week1/

│── Requirement_Analysis_Report.pdf

│── Business_Requirement_Document.pdf

│── SRS_Document.pdf

│── README.md

## Tools Used

* MS Word
* PDF Converter
* GitHub

## Author

Student Name: __________________


Register Number: __________________

Course: Database Management System (DBMS)

## Conclusion

This project establishes the foundation for database design, ER modeling, normalization, SQL implementation, and report generation in subsequent weeks.

# Week 2 – Entity and Relationship Analysis

## Project Title

E-Commerce Order Management Database System

## Overview

This repository contains the Week 2 activity for the E-Commerce Order Management Database System project. The objective of this phase is to analyze the data requirements of the system by identifying entities, attributes, keys, relationships, and cardinalities.

## Contents

### Entity_Analysis_Report.pdf

This document includes:

* Entity Identification
* Entity Attribute List
* Primary Key (PK) Identification
* Foreign Key (FK) Identification
* Constraints such as NOT NULL, UNIQUE, CHECK, and DEFAULT

### Entity_Relationship_Analysis.pdf

This document includes:

* Relationship Analysis
* Entity Relationships
* Cardinality Analysis
* One-to-One Relationships
* One-to-Many Relationships
* Many-to-Many Relationships

## Entities Identified

1. Customer
2. Product
3. Category
4. Order
5. Order_Item
6. Payment
7. Shipment
8. Admin

## Key Features

* Structured database design
* Primary and Foreign Key implementation
* Data integrity through constraints
* Relationship and cardinality analysis
* Support for order management and inventory tracking

## Relationship Summary

| Relationship         | Cardinality                   |
| -------------------- | ----------------------------- |
| Customer – Order     | One-to-Many                   |
| Category – Product   | One-to-Many                   |
| Order – Order_Item   | One-to-Many                   |
| Product – Order_Item | One-to-Many                   |
| Order – Payment      | One-to-One                    |
| Order – Shipment     | One-to-One                    |
| Order – Product      | Many-to-Many (via Order_Item) |

## Folder Structure

Week2/

├── Entity_Analysis_Report.pdf

├── Entity_Relationship_Analysis.pdf

└── README.md

## Conclusion

The Week 2 analysis provides a detailed understanding of the database entities and their relationships for the E-Commerce Order Management Database System. This analysis serves as the foundation for database design and implementation in the upcoming phases of the project.


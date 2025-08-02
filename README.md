# Library Management System Database

## Project Description
This is a complete MySQL database for a Library Management System. It includes all necessary tables to manage library operations including member information, book catalog, loans, fines, and staff.

## Database Schema
The database consists of the following tables:
- members: Stores library member information
- authors: Contains author details
- publishers: Publisher information
- books: Book catalog with availability tracking
- book_authors: Many-to-many relationship between books and authors
- loans: Tracks book loans
- fines: Manages overdue fines
- staff: Library staff information

## How to Set Up
1. Make sure you have MySQL installed
2. Run the library_management_system.sql script in your MySQL client
3. The script will:
   - Create a new database called library_management
   - Create all tables with proper constraints
   - Set up relationships between tables
   - Create necessary indexes

## ER Diagram
[Include a link to your ER diagram here or attach an image]

## Features
- Proper data constraints (NOT NULL, UNIQUE, CHECK)
- Referential integrity with foreign keys
- Appropriate data types for each field
- Comments on all tables for documentation
- Performance indexes on frequently queried columns

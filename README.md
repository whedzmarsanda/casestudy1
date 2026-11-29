Case Study 1: Plant Nursery Information System

Time limit: Two hours
Technology: Basic HTML, PHP, MySQL, and PDO
Project folder: plant-nursery-system
Database: plant_nursery_db
Main table: plants
Complete this assigned case using the standard development guide. Use plain HTML; CSS is optional. Your goal is a working create, list, view, edit, and delete system.
Situation and Problem to Solve
A school plant nursery keeps its seedling inventory in a notebook. The caretaker needs to find plant details, correct the variety or growing area, and update the number of seedlings currently in the nursery.
Build a Plant Nursery Information System for the seedling inventory. One row represents one plant variety in a growing area, and quantity is the number of seedlings. Plant sales and distribution are outside this exercise.
Required Tasks
• Create: Add a plant name, variety, growing area, and quantity.
• View: List plants and open a page showing one entry's complete details.
• Edit: Correct the plant name, variety, or growing area, or update the quantity.
• Delete: Remove an incorrect nursery entry after confirmation.
• Problem rule: Require all fields. Quantity must be a whole number greater than or equal to zero; zero is valid.
Standard Project Structure
Use this exact folder name and the shared eight-file standard:
plant-nursery-system/
├── config.php
├── index.php
├── create.php
├── view.php
├── edit.php
├── delete.php
├── database.sql
└── README.md
Form Fields to Use
Use the same fields on the create and edit forms. Match each HTML input's name to the column name below. All fields are required.
Column / input name	Suggested HTML control	Purpose
plant_name	Text, maximum 150 characters	Plant name
variety	Text, maximum 100 characters	Plant variety
growing_area	Text, maximum 50 characters	Nursery bed or growing area
quantity	Number, minimum 0, step 1	Whole-number seedlings in the nursery

MySQL generates id automatically. Display it in lists and detail pages; use it to identify the record when editing or deleting.
Validation guidance: Check quantity as a whole number before saving; do not simply cast a decimal to an integer. Zero seedlings is valid.
How to Develop This System
Follow the detailed steps in the standard development guide. Use these case-specific assignments:
File	Your development task
database.sql	Copy the schema below and add at least three fictional sample records to plants. Import the file before developing the pages.
config.php	Use the shared PDO connection template and set $dbName = 'plant_nursery_db';. Set the local credentials supplied by your instructor.
index.php	Select rows from plants and show id, plant_name, variety, growing_area, quantity. Add an Add New link and row-specific View, Edit, and Delete links.
view.php	Read the requested ID and display all fields from that row in plants, with a Back link.
create.php	Build the labeled form above, validate it in PHP, and insert plant_name, variety, growing_area, quantity using a prepared statement.
edit.php	Load the existing values, include a hidden ID, validate POST input, and update only that ID. Change quantity to zero and verify the same plant entry ID remains.
delete.php	Display the plant name and growing area before asking for confirmation. Delete only after a POST confirmation; include a Cancel link.
README.md	Explain how to import database.sql, set config.php, and open http://localhost/plant-nursery-system/index.php.

Apply the case rules to both create and edit. Use POST for changes, prepared statements for submitted values, and escaped text when displaying saved values. Follow the shared guide for redirects and handling invalid or missing IDs.
Database: plant_nursery_db
Save this schema in database.sql:
CREATE DATABASE IF NOT EXISTS plant_nursery_db;
USE plant_nursery_db;

CREATE TABLE plants (
    id INT AUTO_INCREMENT PRIMARY KEY,
    plant_name VARCHAR(150) NOT NULL,
    variety VARCHAR(100) NOT NULL,
    growing_area VARCHAR(50) NOT NULL,
    quantity INT NOT NULL
);
Sample record: Plant Name: Tomato; Variety: Cherry; Growing Area: Seedling Bed 1; Quantity: 3.
Check Your Solution
1. Create the sample plant entry and confirm it appears in the list and detail page.
2. Change quantity from 3 to 0. Confirm the change is saved.
3. Submit -1 or 1.5 for quantity. Confirm PHP rejects the input without saving it.
4. Delete the sample entry after confirmation. Confirm it is removed from MySQL.
Submission
Submit plant-nursery-system.zip containing the eight required files and at least three fictional sample records in database.sql. Follow the two-hour schedule, common checks, and 100-point rubric.

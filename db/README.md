![Imaster Patient Records Management System](https://www.codester.com/static/uploads/items/000/053/53342/preview-xl.jpg)

# Imaster Patient Records Management System

#### A comprehensive and efficient healthcare solution designed to streamline patient data management.

## Overview

The **Imaster Patient Records Management System** is a modern, user-friendly solution for managing patient information with precision and efficiency. Designed to meet the needs of healthcare providers, the system allows for seamless addition of new patients, capturing detailed health measurements such as blood pressure, temperature, respiratory rate, weight, pulse rate, and height, while maintaining a comprehensive record of their medical history. It enables fast and intuitive search capabilities, ensuring instant access to patient data when needed. Additionally, it supports recording patient complaints and doctor recommendations, making it easy to track treatment progress and updates. With its robust features and streamlined workflows, the system enhances operational efficiency, improves data accuracy, and empowers healthcare professionals to deliver better patient care.

## Features

Features of the **Imaster Patient Records Management System:**

1. **Total Patient Population Overview:** Monitor the total number of registered patients.
2. **Patient Registration:**
    - Add new patients with detailed personal and medical data
    - Easily register new patients by capturing their personal details and medical history. This feature ensures smooth onboarding and accurate record-keeping for new entries.
3. **Vital Signs Measurement:** Record essential health parameters such as blood pressure (BP), temperature, respiratory rate (RR), weight (WT), pulse rate (PR), and height (HT). This data is critical for assessing a patient’s health status and monitoring changes over time.
4. **Comprehensive Patient Data Capture:** Maintain a detailed record of all patient information, including their medical history, complaints, and prescribed treatments, in one centralized platform for easy access and updates.
5. **Fast Patient Record Search:** Quickly locate patient records with an advanced search feature.
6. **Complaint and Recommendation Logging:** Document patient complaints and capture doctor recommendations in real-time, ensuring all interactions and updates are accurately recorded for future reference.
7. **Update Patient Information:** Edit and update patient details and health records seamlessly to reflect the most current and accurate information, keeping the database up-to-date at all times.

These features combine to deliver a powerful, efficient, and user-friendly system that simplifies patient record management and improves overall healthcare delivery.

## System Requirements

1. **Server:** XAMPP, WAMP, or a live Apache server.
2. **Software Requirements:**
    - **Operating System:** Windows, macOS, or Linux.
    - **Web Browser:** Any modern browser (e.g., Chrome, Firefox, Edge).
    - **Database:** MySQL.
3. **Programming Languages and Technologies Used:** HTML, PHP, JavaScript, jQuery, CSS, MySQL.

## Installation Guide

1. **Download the System:** Obtain the source files for the Imaster Patient Records Management System.
2. **Extract Files:** Unzip the downloaded file into a folder on your local machine or server directory.
3. **Set Up the Server:** Install XAMPP, WAMP, or any live Apache server if not already installed. Start the server and MySQL services.
4. **Database Configuration:**
    - Open phpMyAdmin from your server dashboard.
    - Create a new database (e.g., `patient_records`).
    - Import the `.sql` file provided with the source code into this database.
5. **Configure Database Connection:** Navigate to the db.php file in the system's source code and update the details (e.g., `server name`, `username`, `password`, and `database name`).
6. **Run the System:** Place the extracted files in your server's root directory (htdocs for XAMPP, www for WAMP). Access the system via `http://localhost/[your_folder_name]/`.

## How to Use the System

1. **Accessing the Dashboard:** Log in to view the dashboard displaying total patient population and quick access to features.
2. **Adding a New Patient:** Use the "Add Patient" feature to register new patients by filling in their details.
3. **Recording Vitals:** Input vital signs such as BP, temperature, and other parameters for each patient.
4. **Searching Records:** Use the search bar to find patient records instantly.
5. **Updating Patient Information:** Update records with new complaints or doctor recommendations.

## Support and Troubleshooting

1. **Common Issues:**
    - **Database Connection Error:** Check the db.php file for accurate database credentials.
    - **Server Not Running:** Ensure Apache and MySQL services are started in your XAMPP or WAMP control panel.

## Instructions

- **Username:** admin
- **Password:** admin
# Blood Bank Management System

A web application designed to streamline blood donations, blood requests and inventory management, with separate views for administrators, donors and patients.

## Features

- Admin, donor and patient entry points from the home page navigation
- Donor and patient dashboards
- Management of blood donations and request processing
- Blood inventory tracking
- Project documentation in the repository, including control-flow, schema and ER diagrams and a project report (`bbms report FINAL.pdf`)

## Tech Stack

- PHP
- MySQL (managed through phpMyAdmin in the setup guide)
- Bootstrap
- Apache, via XAMPP

## Getting Started

See `Installation guide.txt` in this repository for the full walkthrough. In outline:

1. Place the project folder in `xampp/htdocs`.
2. Start the Apache and MySQL services in XAMPP.
3. Create a database named `bbms` in phpMyAdmin and import the project's `.sql` file.
4. Open `localhost/bbms/index.php` in your browser.
5. Register or log in as a donor or patient, or use the admin login.

> **Note:** The repository root currently contains `index.php`, `logout.php`, the installation guide and the project report. The `admin/`, `donor/` and `patient/` areas, Bootstrap/CSS assets and the database `.sql` file referenced by the guide and by `index.php` are not present in the root listing, so the complete application cannot be run from this checkout alone until those files are added.

## Screenshots and Diagrams

### Control Flow Diagram
![Control flow diagram](https://github.com/sumeetpatil01/Blood-Bank-Management-System/assets/136491586/64c74090-5de7-4479-be8b-ee471c2d2169)

### Schema Diagram
![Schema diagram](https://github.com/sumeetpatil01/Blood-Bank-Management-System/assets/136491586/3acc592d-f779-4659-8d81-215336ebac53)

### ER Diagram
![ER diagram](https://github.com/sumeetpatil01/Blood-Bank-Management-System/assets/136491586/34da3e50-5f02-4eae-bf3a-095c9fce4494)

### Admin Login Page
![Admin login page](https://github.com/sumeetpatil01/Blood-Bank-Management-System/assets/136491586/826ba15d-eb54-4092-b34f-90d6133602d4)

### Donor Dashboard
![Donor dashboard](https://github.com/sumeetpatil01/Blood-Bank-Management-System/assets/136491586/c612ff49-c533-4311-8b74-8212929d9825)

### Patient Dashboard
![Patient dashboard](https://github.com/sumeetpatil01/Blood-Bank-Management-System/assets/136491586/57531913-2833-4896-89ee-203e323d1435)

## Author

**Sumeet Patil**

- GitHub: https://github.com/sumeetpatil01
- LinkedIn: https://www.linkedin.com/in/sumeet-patil-2b70bb227
- LeetCode: https://leetcode.com/u/sumeetpatil01/
- Portfolio: https://main--sumeetpatil-portfolio.netlify.app

Feedback Management System
A web-based application for collecting, managing, and analyzing user feedback efficiently.

🌟 Features
User Authentication - Secure login/signup system

Feedback Submission - Easy-to-use feedback form

Admin Dashboard - Manage users and feedback

Responsive Design - Works on all devices

Categorization - Organize feedback by categories

🛠️ Tech Stack
Frontend: HTML, CSS, JavaScript, Bootstrap

Backend: PHP

Database: MySQL

Server: XAMPP/WAMP

📋 Prerequisites
XAMPP or WAMP server

PHP 7.4 or higher

MySQL 5.7 or higher

Web browser

🚀 Installation
Step 1: Clone the Repository
bash
git clone https://github.com/Shashank120404/Feedback-management-system.git
cd Feedback-management-system
Step 2: Setup Database
Start your XAMPP/WAMP server

Open phpMyAdmin (http://localhost/phpmyadmin)

Create a new database named feedback_system

Import the SQL file from database/feedback_system.sql (if available)

Step 3: Configure Database
Update database credentials in config/database.php:

php
$host = 'localhost';
$dbname = 'feedback_system';
$username = 'root';
$password = '';
Step 4: Run the Application
Copy the project folder to htdocs (XAMPP) or www (WAMP)

Open browser and navigate to:

text
http://localhost/Feedback-management-system
📁 Project Structure
text
Feedback-management-system/
├── assets/          # CSS, JS, images
├── config/          # Database configuration
├── admin/           # Admin panel files
├── user/            # User dashboard files
├── includes/        # Common PHP files
├── database/        # SQL files
└── README.md
👥 User Roles
Regular User
Register/Login to account

Submit feedback

View own feedback history

Update profile

Admin
Manage all users

View all feedback submissions

Delete inappropriate content

Analytics dashboard

🎯 Usage
For Users:

Register a new account or login

Navigate to "Submit Feedback"

Fill out the feedback form

View your feedback history

For Admins:

Login with admin credentials

Access admin dashboard

Manage users and feedback

View system analytics

🔧 Configuration
Database Setup
The system will automatically create necessary tables if they don't exist.

Admin Account
Default admin credentials (if not set in database):

Email: admin@example.com

Password: admin123

🤝 Contributing
Fork the project

Create your feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

📝 License
This project is licensed under the MIT License - see the LICENSE file for details.

👨‍💻 Author
Shashank

GitHub: @Shashank120404

🐛 Bug Reports
If you encounter any bugs, please create an issue with:

Description of the bug

Steps to reproduce

Expected behavior

Screenshots (if applicable)

🔮 Future Enhancements
Email notifications

Advanced analytics

Mobile app

API development

Multi-language support

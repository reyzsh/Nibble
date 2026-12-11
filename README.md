NIBBLE

Skip the Queue. Grab a Bite.

Live Website · Source Code · Report an Issue

⸻

Overview

Nibble is a full-stack campus food ordering platform designed to digitize and streamline the campus dining experience.

The application enables students to browse food menus, manage their shopping carts, place orders, and complete digital payments through an intuitive web interface.

By integrating modern web technologies, backend services, and digital payment solutions, Nibble provides a convenient alternative to traditional food ordering systems, reducing unnecessary waiting times and improving operational efficiency.

Project Objectives

* Digitize the traditional campus food ordering process.
* Reduce long queues and unnecessary waiting times.
* Provide a seamless and intuitive ordering experience.
* Integrate digital payment processing.
* Simplify administrative and order management operations.

Live Website

Visit: https://reyzsh.github.io/Nibble/

Key Features

User Experience

* User login and registration interface.
* Interactive and categorized food menus.
* Dynamic shopping cart management.
* Automatic quantity and price calculation.
* Streamlined checkout experience.
* Responsive and intuitive user interface.
* Seamless navigation across application pages.

Payment Processing

* Razorpay payment gateway integration.
* Backend payment order creation.
* Server-side payment verification.
* Digital checkout functionality.
* Transaction processing.

Administration

* Administrative dashboard.
* Centralized order management.
* Customer order monitoring.
* Simplified order processing.

Backend Services

* Node.js and Express.js server architecture.
* REST-style API endpoints.
* Email notification integration using Nodemailer.
* Environment-based credential management.
* Client-server communication.
* Static asset management.

Technology Stack

Technology	Implementation
HTML5	Application structure
CSS3	User interface and responsive design
JavaScript	Client-side logic and interactivity
Node.js	Server-side runtime
Express.js	Backend framework and API development
Razorpay	Digital payment gateway
Nodemailer	Email notification services
Dotenv	Environment configuration
Git	Version control
GitHub	Source code management
GitHub Pages	Frontend deployment

System Architecture

┌─────────────────────────────┐
│   Student / Administrator   │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│      Frontend Interface     │
│    HTML · CSS · JavaScript  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│         Backend API         │
│     Node.js · Express.js    │
└────────┬───────────┬────────┘
         │           │
         ▼           ▼
┌─────────────┐ ┌─────────────┐
│  Razorpay   │ │ Nodemailer  │
│  Payments   │ │    Email    │
└─────────────┘ └─────────────┘

Nibble follows a client-server architecture that separates frontend presentation from backend application logic and third-party service integrations.

Project Structure

Nibble/
│
├── docs/                  # Frontend deployment files
├── public/                # Frontend application assets
├── test/                  # Testing resources
├── server.js              # Express backend server
├── package.json           # Project dependencies
├── package-lock.json      # Dependency lock file
├── .env.example           # Environment configuration
├── .gitignore             # Git exclusions
├── RAZORPAY_SETUP.md      # Payment documentation
├── LICENSE                # Project license
└── README.md              # Project documentation

Application Workflow

Launch Nibble
      │
      ▼
Login / Registration
      │
      ▼
Browse Food Menu
      │
      ▼
Add Items to Cart
      │
      ▼
Review Order
      │
      ▼
Proceed to Checkout
      │
      ▼
Razorpay Payment
      │
      ▼
Payment Verification
      │
      ▼
Order Processing

Local Installation

Prerequisites

* Node.js
* npm
* Git
* Modern web browser
* Razorpay API credentials

Clone the Repository

git clone https://github.com/Reyzsh/Nibble.git

Navigate to the Project Directory

cd Nibble

Install Dependencies

npm install

Configure Environment Variables

Create a .env file in the root directory using .env.example as a reference.

PORT=3000
RAZORPAY_KEY_ID=your_key_id
RAZORPAY_KEY_SECRET=your_key_secret
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your_email
SMTP_PASS=your_app_password
MAIL_FROM=your_email
PARENT_EMAIL=recipient_email

Start the Server

npm start

Access the Application

http://localhost:3000

Payment Gateway Integration

Nibble integrates Razorpay to facilitate digital payments through a structured transaction workflow.

* Backend payment order generation.
* Razorpay Checkout integration.
* Payment response handling.
* Server-side payment signature verification.
* Transaction validation.

Payment credentials are managed through environment variables to prevent unnecessary exposure of sensitive information.

Security and Configuration

The application follows a structured approach to credential management and payment processing, including:

* Environment-based API credential management.
* Server-side payment verification.
* Separation of frontend and backend logic.
* Exclusion of sensitive configuration files from version control.

Technical Highlights

* Full-stack web application development.
* REST-style API design and implementation.
* Third-party payment gateway integration.
* Server-side transaction verification.
* Automated email notification services.
* Dynamic client-side state management.
* Responsive web interface development.
* Environment configuration and dependency management.
* Git-based version control and web deployment.

Deployment

The frontend application is publicly accessible through GitHub Pages, with backend services powered by Node.js and Express.js.

Live Application: https://reyzsh.github.io/Nibble/

Source Repository: https://github.com/Reyzsh/Nibble

Contributing

Contributions and constructive suggestions are welcome.

git checkout -b feature/your-feature
git add .
git commit -m "Add new feature"
git push origin feature/your-feature

Submit a pull request to propose changes.

License

This project is distributed under the MIT License. Refer to the LICENSE file for additional information.

Developer

Reyaansh Singh

Computer Science Engineering Student | Software Developer

GitHub

⸻

NIBBLE — Making every campus bite effortless.

Copyright © 2026 Nibble.
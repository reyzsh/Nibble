NIBBLE

Skip the Queue. Grab a Bite.

Explore Website · Report a Bug · Request a Feature

⸻

Overview

Nibble is a full-stack campus food ordering platform designed to simplify the everyday dining experience for college students.

The platform bridges the gap between students and campus food vendors by providing a digital environment where users can explore food menus, manage their carts, place orders, and initiate online payments without standing in long queues.

Built with simplicity, accessibility, and scalability in mind, Nibble aims to modernize traditional campus food ordering through technology.

The Problem

College students frequently encounter challenges when ordering food on campus:

* Long queues during lunch breaks.
* Limited time between lectures.
* Lack of digital menu accessibility.
* Inefficient manual order management.
* Limited online payment options.

Nibble addresses these challenges by introducing a centralized digital food ordering experience.

Features

Student Experience

* User login and registration interface.
* Categorized food menus.
* Interactive shopping cart.
* Dynamic quantity and price calculation.
* Streamlined checkout experience.
* Razorpay payment integration.
* User-friendly navigation.

Administration

* Administrative dashboard.
* Centralized order management.
* Monitoring of customer orders.
* Simplified order processing.

Backend

* REST-style API architecture.
* Express.js server.
* Razorpay order creation and payment verification integration.
* Email notification support using Nodemailer.
* Environment-based credential configuration.
* Static frontend asset serving.

Technology Stack

Technology	Purpose
HTML5	Application structure
CSS3	Styling and interface design
JavaScript	Client-side functionality
Node.js	Backend runtime
Express.js	Server and API development
Razorpay	Online payment processing
Nodemailer	Email notification support
Dotenv	Environment configuration
Git & GitHub	Version control
GitHub Pages	Frontend hosting

System Architecture

            Student / Administrator
                       |
                       v
              Web Application
           HTML, CSS, JavaScript
                       |
                       v
               REST-style API
                       |
                       v
            Node.js + Express.js
                /            \
               v              v
         Razorpay API      Nodemailer
           Payments      Notifications

The frontend handles user interaction, while the backend manages application logic, order processing, and third-party service integration.

Project Structure

Nibble/
│
├── docs/                  # Frontend publishing files
├── public/                # Application frontend
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   └── ...
│
├── test/                  # Testing resources
├── server.js              # Backend application
├── package.json           # Project dependencies
├── package-lock.json
├── .env.example           # Environment template
├── .gitignore
├── RAZORPAY_SETUP.md      # Payment configuration
├── LICENSE
└── README.md

Getting Started

Prerequisites

Ensure the following tools are installed:

* Node.js
* npm
* Git
* A modern web browser
* A Razorpay account for payment testing

1. Clone the Repository

git clone https://github.com/Reyzsh/Nibble.git

2. Navigate to the Project

cd Nibble

3. Install Dependencies

npm install

4. Configure Environment Variables

Create a .env file in the root directory using .env.example as a reference.

PORT=3000
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
MAIL_FROM=your_email@gmail.com
PARENT_EMAIL=recipient_email@gmail.com

Never expose or commit private API keys, passwords, or environment credentials to a public repository.

5. Start the Application

npm start

6. Open the Application

Visit the following address in your browser:

http://localhost:3000

Application Workflow

Open Nibble
     ↓
Login / Register
     ↓
Browse Food Menu
     ↓
Add Items to Cart
     ↓
Review Order
     ↓
Proceed to Checkout
     ↓
Complete Payment
     ↓
Verify Payment
     ↓
Order Processing

Payment Integration

Nibble integrates Razorpay to support digital transactions.

The intended payment workflow consists of:

1. The customer selects items and proceeds to checkout.
2. The backend creates a Razorpay order.
3. Razorpay Checkout is displayed to the customer.
4. The customer completes the transaction.
5. Payment details are returned for server-side verification.
6. The application processes the verified payment.

For detailed configuration instructions, refer to RAZORPAY_SETUP.md.

Use Razorpay test credentials during development.

Security Considerations

Nibble incorporates environment-based credential management and server-side payment verification logic.

Before production deployment, the following should be implemented or thoroughly validated:

* Secure user authentication.
* Password hashing and protected sessions.
* Role-based access control.
* Server-side input validation.
* Server-side price calculation.
* HTTPS-encrypted communication.
* API rate limiting.
* Payment signature verification.
* Secure database storage.
* Protection against unauthorized administrative access.

Deployment

Frontend

The frontend publishing URL is:

https://reyzsh.github.io/Nibble/

Backend

The Node.js backend can be deployed using cloud hosting platforms such as:

* Render
* Railway
* Fly.io
* AWS

GitHub Pages supports static frontend hosting only. Backend-dependent functionality, including payment processing and email notifications, requires a separately running backend server.

Development Roadmap

* [x]	Core frontend development
* [x]	Food menu interface
* [x]	Shopping cart functionality
* [x]	Node.js and Express.js backend
* [x]	Razorpay integration
* [x]	Email notification integration
* [x]	Basic administrative interface
* [ ]	Production backend deployment
* [ ]	Persistent database integration
* [ ]	Secure authentication and authorization
* [ ]	Real-time order tracking
* [ ]	Dedicated vendor dashboard
* [ ]	Estimated preparation time
* [ ]	Order history
* [ ]	Customer ratings and reviews
* [ ]	Promotional offers and discount coupons
* [ ]	Multi-campus support
* [ ]	Progressive Web App support

Future Vision

Nibble aims to evolve beyond a conventional campus food ordering application into a comprehensive campus dining ecosystem.

Future development will focus on improving vendor operations, reducing student waiting times, introducing intelligent food recommendations, enabling real-time order updates, and expanding accessibility across multiple educational institutions.

The long-term vision is to create a reliable, scalable, and student-centric digital dining platform.

Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.

git checkout -b feature/your-feature

3. Commit your changes.

git commit -m "Add new feature"

4. Push the branch.

git push origin feature/your-feature

5. Open a pull request.

Bug Reports

If you encounter any issues or have suggestions for improving Nibble, please open an issue through the GitHub Issues section.

License

This project is distributed under the MIT License.

See the LICENSE file for additional information.

Developer

Reyaansh Singh

Computer Science Student | Developer

GitHub Profile

⸻

NIBBLE — Making every campus bite effortless.

If you find this project interesting, consider giving the repository a ⭐.

Copyright © 2026 Nibble. Built for students, by students.
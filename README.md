# NIBBLE

### Skip the Queue. Grab a Bite.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-02042B?style=for-the-badge&logo=razorpay&logoColor=white)
![Status](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)

**[Live Website](https://reyzsh.github.io/Nibble/)** · [Source Code](https://github.com/Reyzsh/Nibble) · [Report an Issue](https://github.com/Reyzsh/Nibble/issues)

---

## Overview

**Nibble** is a full-stack campus food ordering platform designed to digitize and streamline the campus dining experience. It enables students to browse menus, manage their carts, place orders and access digital checkout through an intuitive web interface.

The project combines frontend development, backend APIs, payment gateway integration and email notification services to provide a convenient alternative to traditional campus food ordering.

## Key Features

- User login and registration interface
- Categorized food menus and intuitive navigation
- Dynamic shopping cart and automatic price calculation
- Razorpay checkout and payment verification integration
- Administrative interface and order management
- Email notification integration using Nodemailer
- Environment-based credential management

## Technology Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Application structure |
| CSS3 | Interface styling |
| JavaScript | Client-side logic |
| Node.js | Backend runtime |
| Express.js | Server and API development |
| Razorpay | Digital payment integration |
| Nodemailer | Email notifications |
| Dotenv | Environment configuration |
| Git and GitHub | Version control |
| GitHub Pages | Frontend hosting |

## System Architecture

```mermaid
flowchart TD
    A[Student / Administrator] --> B[Frontend: HTML, CSS, JavaScript]
    B --> C[Backend: Node.js and Express]
    C --> D[Razorpay Payments]
    C --> E[Nodemailer Notifications]
```

Nibble follows a client-server architecture that separates frontend presentation from backend logic and third-party service integrations.

## Application Workflow

```mermaid
flowchart TD
    A[Browse Menu] --> B[Add Items to Cart]
    B --> C[Review Order]
    C --> D[Checkout]
    D --> E[Razorpay Payment]
    E --> F[Payment Verification]
    F --> G[Order Processing]
```

## Project Structure

- `docs/` — Frontend publishing files
- `public/` — Frontend application assets
- `test/` — Testing resources
- `server.js` — Express backend server
- `package.json` — Project dependencies
- `.env.example` — Environment configuration template
- `RAZORPAY_SETUP.md` — Payment configuration documentation
- `README.md` — Project documentation

## Local Installation

### Prerequisites

- Node.js and npm
- Git
- A modern web browser
- Razorpay credentials for payment functionality

### Clone and install

```bash
git clone https://github.com/Reyzsh/Nibble.git
cd Nibble
npm install
```

### Configure the environment

Create a `.env` file in the project root using `.env.example` as a reference. Configure the required Razorpay and email service credentials. Keep private credentials out of version control.

### Start the application

```bash
npm start
```

Open `http://localhost:3000` in your browser, or use the port configured in your environment.

## Payment Integration

Nibble integrates Razorpay Checkout with backend order creation and server-side payment verification. Payment credentials are managed through environment variables.

See [RAZORPAY_SETUP.md](RAZORPAY_SETUP.md) for configuration details.

## Technical Highlights

- Full-stack client-server application architecture
- REST-style API development using Express.js
- Third-party payment gateway integration
- Server-side payment signature verification
- Email notification services
- Dynamic client-side state management
- Git-based version control and web deployment

## Deployment

The frontend is publicly accessible through GitHub Pages. Backend services are implemented using Node.js and Express.js.

**Live Application:** [reyzsh.github.io/Nibble](https://reyzsh.github.io/Nibble/)

**Repository:** [Reyzsh/Nibble](https://github.com/Reyzsh/Nibble)

## Contributing

Suggestions and improvements are welcome through GitHub issues and pull requests.

## Developers

**Reyaansh Singh**

[GitHub Profile](https://github.com/Reyzsh)

**Riddhima Singh**

[GitHub Profile](https://github.com/SinghRiddhima)

---

**NIBBLE — Making every campus bite effortless.**

Copyright © 2026 Nibble.

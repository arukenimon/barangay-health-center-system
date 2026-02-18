## 📌 Overview

This repository contains our Capstone Project: **Barangay Calumpang Health Center Management System** - a comprehensive digital healthcare platform designed to modernize and streamline health services at the barangay (community) level in the Philippines.

The system digitizes essential healthcare operations including patient management, appointment scheduling, medical records, prescription tracking, vaccine administration, inventory management, and health program coordination. Built with modern full-stack technologies, it aims to improve healthcare accessibility and service delivery for barangay residents.

🔗 GitHub Repository: https://github.com/OXWiz666/capstone

## 🚀 Key Features

### 📋 Patient Management
- Comprehensive patient registration and medical records
- Medical history tracking with attachment support
- Patient queue management system
- Emergency contact information

### 📅 Appointment System
- Online appointment scheduling
- Automated email confirmations and status updates
- Doctor availability management
- Service type and schedule coordination

### 💊 Medical Services
- Electronic prescription management
- Medicine inventory tracking with stock movements
- Vaccine record and schedule management
- Medical certificate generation

### 👨‍⚕️ Doctor & Staff Management
- Doctor profiles with specialties and departments
- Doctor availability and status tracking
- Role-based access control
- Activity logging and audit trails

### 📦 Inventory Management
- Medical supply and medicine stock tracking
- Stock movement monitoring
- Category-based inventory organization
- Low stock alerts and reporting

### 🏥 Health Programs
- Community health program management
- Program registration and participant tracking
- Session scheduling and attendance
- Program type categorization

### 🔐 Security Features
- Password history tracking
- Security question verification
- Email verification system
- Activity logs for audit compliance

### 📊 Communication & Reporting
- Email notifications for appointments and programs
- Contact form for inquiries
- Inventory summary reports (Excel export)
- Real-time notifications system

## 🛠️ Technologies Used

### Frontend
- **React JS** - Component-based UI
- **Inertia.js** - SPA without building an API
- **Tailwind CSS** - Utility-first styling
- **Bootstrap CSS** - Additional UI components
- **Livewire** - Real-time UI components

### Backend
- **Laravel 11** - PHP framework
- **MySQL/MariaDB** - Database management
- **Laravel Sanctum** - API authentication
- **Laravel Queue** - Background job processing
- **Laravel Reverb** - WebSocket server

### Additional Tools
- **Maatwebsite Excel** - Excel import/export
- **Yajra Address** - Philippine address system
- **PHPMailer** - Email functionality
- **Pusher** - Real-time events
- **Vite** - Frontend build tool

## 🏗️ Project Structure

```
📦 capstone  
├── 📂 app/
│   ├── 📂 Http/Controllers/    # API & Web controllers
│   ├── 📂 Models/              # Eloquent models (Patient, Appointment, etc.)
│   ├── 📂 Mail/                # Email templates & notifications
│   ├── 📂 Livewire/            # Real-time components
│   ├── 📂 Services/            # Business logic services
│   └── 📂 Exports/             # Excel export handlers
├── 📂 resources/  
│   ├── 📂 js/                  # React components (Inertia JS)  
│   ├── 📂 views/               # Blade templates
│   └── 📂 css/                 # Stylesheets
├── 📂 database/
│   ├── 📂 migrations/          # Database schema
│   └── 📂 seeders/             # Sample data
├── 📂 routes/
│   ├── web.php                 # Web routes
│   ├── api.php                 # API routes  
│   └── auth.php                # Authentication routes
├── 📂 config/                  # Laravel configurations  
├── 📂 public/                  # Compiled assets & uploads
├── 📜 vite.config.js           # Vite configuration  
├── 📜 package.json             # Frontend dependencies  
├── 📜 composer.json            # PHP dependencies  
└── 📜 README.md                # Project documentation
```  


## 🚀 Getting Started

Prerequisites

PHP 8.1+ (For Laravel)
Node.js 16+ (For React & Vite)
Composer (PHP package manager)
MySQL XAMPP (Database)

## Installation

Clone the repository:
```bash
git clone https://github.com/OXWiz666/capstone.git
cd capstone
```

Install PHP dependencies:
```bash
composer install
```

Install JavaScript dependencies:
```bash
npm install
```

Set up environment file:
Copy .env.example to .env
Configure database settings in .env

```bash
php artisan key:generate
```

Run migrations & seed data (if needed):

```bash
php artisan migrate --seed
```

Start the development server:
```bash
npm run dev  # For frontend (Vite + React)
php artisan serve  # For Laravel backend
```

📄 Documentation
[Laravel Documentation](https://laravel.com/docs/12.x)
[Inertia JS Docs](https://inertiajs.com/)
[Tailwind CSS](https://tailwindcss.com/docs/installation/using-vite)
[React](https://react.dev/learn)

🙏 Acknowledgments
Special thanks to our mentors & advisors.
Built with Laravel, Inertia JS, and React for a modern full-stack experience.

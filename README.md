# Mowet Mental Health Centre Web App

A Laravel-based management system for **Mowet Kenya** (a service of **Momentum Wellness Trust**).

[![Laravel](https://img.shields.io/badge/Laravel-10.x-FF2D20?style=flat&logo=laravel)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4?style=flat&logo=php)](https://php.net)

## About Mowet Kenya

Mowet Kenya is a leading mental health and addiction recovery service provider in Kenya, founded in 2018. It offers compassionate, evidence-based care including:

- Inpatient rehabilitation
- Home-based detox
- Psychological counselling (individual & group)
- Wellness programs
- Corporate wellness & Employee Assistance Programs (EAPs)
- Occupational therapy
- Neuropsychological assessments

**Website:** [https://www.mowet.co.ke](https://www.mowet.co.ke)  
**Contact:** info@mowet.co.ke | 0708 046 101 | 0707 727 913 | 0720 200 220  
**Location:** Nairobi, Kenya (24/7 operations)

## About This Application

This is the internal **Mowet System** — a web-based management platform for day-to-day operations at the centre. It supports staff (admins, counsellors, specialists) in managing patients, clients, therapy sessions, discharges, reviews, orders, and field activities (including live location tracking).

**Live system:** [http://mowetsystem.av.ke](http://mowetsystem.av.ke)

## Key Features

- **Patient & Client Management** — Full CRUD for patients and clients
- **Staff Management** — Admins, Counsellors, and Specialists
- **Session Management** — Schedule and track therapy/counselling sessions
- **Discharge & Review Workflows**
- **Orders Management**
- **Live Location & Trip Tracking** — Real-time trails, stopovers, and daily location history for counsellors/staff in the field
- **User Authentication** — Login, signup, and verified access
- **Dashboard** — Central overview of operations

## Tech Stack

- **Backend:** Laravel 10.x (PHP 8.1+)
- **Authentication:** Laravel Sanctum + custom auth
- **Frontend:** Blade + Vite
- **Database:** MySQL / MariaDB
- **Other:** Soft deletes, location tracking APIs

## Prerequisites

- PHP >= 8.1
- Composer
- Node.js & npm
- MySQL or compatible database
- Git

## Installation

```bash
# Clone the repository
git clone https://github.com/JavisOtieno/Mowet-Mental-Health-Centre-Web-App-Laravel-Based.git
cd Mowet-Mental-Health-Centre-Web-App-Laravel-Based

# Install PHP dependencies
composer install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Configure your database in .env
# DB_DATABASE=mowet
# DB_USERNAME=root
# DB_PASSWORD=

# Run migrations
php artisan migrate

# (Optional) Seed database
# php artisan db:seed

# Install frontend dependencies and build assets
npm install
npm run build
# or for development: npm run dev

# Start the development server
php artisan serve

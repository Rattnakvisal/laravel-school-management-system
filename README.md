# School Management System

<p align="center">
  <a href="https://chunrattnakvisal.gumroad.com/l/school-management-system">
    <img src="assets/school-preview.jpg" width="100%" alt="TechBridge Laravel 12 School Management System — Admin, Staff, Teacher, and Student dashboards" />
  </a>
</p>

<p align="center">
  <a href="https://chunrattnakvisal.gumroad.com/l/school-management-system">
    <img src="https://img.shields.io/badge/Get_Full_Source_Code-Gumroad-FF90E8?style=for-the-badge&logo=gumroad&logoColor=black" alt="Get Full Source Code on Gumroad" />
  </a>
  <a href="https://www.youtube.com/watch?v=4r9jV45D7Bk">
    <img src="https://img.shields.io/badge/Watch_Walkthrough-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch Walkthrough Demo on YouTube" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 12" />
  <img src="https://img.shields.io/badge/PHP-8.2+-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8.2+" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL 8" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose" />
</p>

A **Laravel 12** school operations platform with a public website and role-based workspaces for administrators, staff, teachers, and students.

> **Official Showcase & Documentation:** Download the complete, unencrypted source code package on **[Gumroad](https://chunrattnakvisal.gumroad.com/l/school-management-system)**, then follow the Docker or local setup instructions below.

## Features

- Users, classes, subjects, schedules, and attendance
- Assignments, grades, notices, and leave requests
- Payments, financial reports, and PDF/Excel exports
- Email or phone authentication with Telegram OTP
- Google OAuth and role-based access control
- Responsive Blade interface with Tailwind CSS and Vite

## Technology

- PHP 8.2+ and Laravel 12
- MySQL 8
- Blade, Tailwind CSS 4, and Vite 7
- Nginx, PHP-FPM, Node.js, and Docker Compose
- Pest/PHPUnit

## Quick Start with Docker

Docker Desktop is the only requirement for this setup.

### 1. Create the environment file

```powershell
Copy-Item .env.example .env
```

On macOS or Linux:

```bash
cp .env.example .env
```

Docker uses these settings:

```env
APP_URL=http://127.0.0.1:8001
APP_PORT=8001
DOCKER_DB_HOST=db
DOCKER_DB_PORT=3306
DOCKER_DB_DATABASE=school_management_system
DOCKER_DB_USERNAME=laravel
DOCKER_DB_PASSWORD=laravel
DOCKER_DB_ROOT_PASSWORD=root
```

`db:3306` is available only inside Docker. It does not conflict with local MySQL on `127.0.0.1:3308`.

### 2. Start the application

```bash
docker compose up -d --build
```

The first start downloads images and installs PHP and Node dependencies, so it may take several minutes.

### 3. Initialize Laravel

```bash
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed
docker compose exec app php artisan storage:link
```

If the storage link already exists, skip the final command.

### 4. Open the application

Visit <http://127.0.0.1:8001>.

Default administrator account:

```text
Email: admin@example.com
Password: Admin@123456
```

Change the `INITIAL_ADMIN_*` values in `.env` before the first migration to use different credentials.

## Docker Commands

```bash
# Show service status
docker compose ps

# Follow application logs
docker compose logs -f app web

# Stop the application and keep its data
docker compose down

# Start it again
docker compose up -d

# Rebuild after changing Docker configuration
docker compose up -d --build

# Run an Artisan command
docker compose exec app php artisan <command>
```

To completely reset the Docker environment:

```bash
docker compose down -v
docker compose up -d --build
docker compose exec app php artisan migrate --seed
```

> **Warning:** `docker compose down -v` permanently deletes the Docker database volume. It does not delete your separate local MySQL database.

## Database Ports

| Runtime | Host | Port | Purpose |
| --- | --- | ---: | --- |
| Docker Laravel | `db` | `3306` | Docker's internal MySQL service |
| Local Laravel | `127.0.0.1` | `3308` | Locally installed MySQL server |

Docker MySQL is intentionally not published to Windows, preventing a conflict with local MySQL on port `3308`.

## Local Installation without Docker

Requirements: PHP 8.2+, Composer 2, Node.js 20+, npm, and MySQL 8.

```bash
composer install
npm install
```

Create `.env` and configure the local database:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3308
DB_DATABASE=school_management_system
DB_USERNAME=root
DB_PASSWORD=your_password
```

Initialize and run the project:

```bash
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
npm run build
php artisan serve --host=127.0.0.1 --port=8001
```

For frontend hot reload, run `npm run dev` in another terminal.

## Roles and Permissions

Every authenticated account has one of four roles. After login, the application redirects the user to the dashboard for that role and protects role-specific pages with middleware.

| Role | Access and responsibilities |
| --- | --- |
| Administrator | Full system access, including accounts, academics, attendance, finance, reports, website content, and settings |
| Staff | Access only to the administrative sections assigned by an administrator |
| Teacher | Manages assigned classes, attendance, assignments, grades, leave requests, notices, and profile settings |
| Student | Views subjects, schedule, attendance, grades, assignments, notices, and manages submissions and leave requests |

### Administrator

Administrators can:

- Create, edit, deactivate, and delete staff, teacher, and student accounts
- Assign individual permissions to staff accounts
- Manage classes, subjects, programs, and study schedules
- Review student progress and attendance
- Record teacher attendance and approve or reject teacher leave requests
- Manage student payments and export finance reports
- Export student, teacher, payment, and system reports to PDF or Excel
- Review public contact messages
- Edit public website content and system settings

The administrator dashboard is available at `/admin/dashboard`.

### Staff

Staff accounts use permission-based access. An administrator can grant any combination of these areas:

- Student records
- Faculty records
- Class management
- Academic programs
- Academic timetable
- Student progress
- Finance office
- Contact messages
- Student attendance
- Faculty attendance
- Website content
- System settings

A staff member can open only the assigned sections. Direct requests to unassigned pages are rejected. Staff cannot manage administrator/staff accounts or access general reports unless the application permissions are extended.

The staff dashboard is available at `/staff/dashboard`.

### Teacher

Teachers can:

- View assigned classes and schedules
- Record student attendance
- Approve or reject student leave requests
- Create and manage assignments
- Record and manage student grades
- Submit their own leave requests
- Read notices and notifications
- Update their profile and password

The teacher dashboard is available at `/teacher/dashboard`.

### Student

Students can:

- View enrolled subjects, schedule, attendance, and grades
- View assignments and submit or remove their work
- Create and track leave requests
- Read notices and notifications
- Update their password

The student dashboard is available at `/student/dashboard`.

## Application URLs

| Area | URL |
| --- | --- |
| Public website | `/` |
| Login | `/login` |
| Administrator | `/admin/dashboard` |
| Staff | `/staff/dashboard` |
| Teacher | `/teacher/dashboard` |
| Student | `/student/dashboard` |

## Telegram OTP

Configure the bot in `.env`:

```env
TELEGRAM_BOT_TOKEN=
TELEGRAM_BOT_USERNAME=
TELEGRAM_ADMIN_CHAT_ID=
TELEGRAM_WEBHOOK_SECRET=
```

For Docker-based local development:

```bash
docker compose exec app php artisan telegram:webhook:delete
docker compose exec app php artisan telegram:poll
```

Open the bot in Telegram and link the administrator phone number:

```text
link 012345678
```

Use a public HTTPS webhook instead of polling in production.

## Optional Integrations

### Google OAuth

```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://127.0.0.1:8001/auth/google/callback
GOOGLE_ALLOW_AUTO_CREATE=false
GOOGLE_DEFAULT_ROLE=student
```

### Email

Set the `MAIL_*` values in `.env` using your SMTP provider. Never commit SMTP passwords or application credentials.

## Development Commands

```bash
# Run tests
php artisan test

# Format PHP code
./vendor/bin/pint

# Build frontend assets
npm run build

# Clear Laravel caches
php artisan optimize:clear

# Inspect migrations
php artisan migrate:status
```

Inside Docker, prefix Artisan commands with `docker compose exec app`.

## Project Structure

```text
app/                 Models, services, middleware, and controllers
config/              Application configuration
database/migrations/ Database schema
database/seeders/    Initial and sample data
docker/              PHP and Nginx container configuration
resources/css/       Tailwind CSS entry point
resources/js/        Frontend JavaScript
resources/views/     Blade templates
routes/              Web, console, and role-specific routes
tests/               Pest unit and feature tests
```

For a guided code walkthrough, the package also includes a dedicated **Self-Study Guide** (`SELF_STUDY_GUIDE.md`) inside the [Gumroad download](https://chunrattnakvisal.gumroad.com/l/school-management-system).

## Troubleshooting

### Port `3308` is already in use

Do not publish Docker MySQL on port `3308`; that port belongs to local MySQL. Docker Laravel connects internally to `db:3306`.

### Laravel cannot connect to Docker MySQL

Confirm `.env` contains:

```env
DOCKER_DB_HOST=db
DOCKER_DB_PORT=3306
```

Then clear cached configuration:

```bash
docker compose exec app php artisan optimize:clear
```

### Missing application key

```bash
docker compose exec app php artisan key:generate
```

### Uploaded files are not visible

```bash
docker compose exec app php artisan storage:link
```

### Frontend assets are missing

```bash
docker compose run --rm assets
```

## Security

- Never commit `.env`, OAuth secrets, SMTP passwords, or Telegram tokens.
- Replace the default administrator password before deployment.
- Use `APP_DEBUG=false` in production.
- Serve production traffic over HTTPS.
- Back up the database and uploaded files before migrations or deployment.

---

## Get the Full Source Code

- **Gumroad:** https://chunrattnakvisal.gumroad.com/l/school-management-system
- **Walkthrough Demo:** https://www.youtube.com/watch?v=4r9jV45D7Bk
- **Author:** [Chun Rattnakvisal](https://github.com/Rattnakvisal) · [LinkedIn](https://www.linkedin.com/in/chun-rattnakvisal-3a24a0361/) · [Portfolio](https://portfolio-gvmm.onrender.com/)

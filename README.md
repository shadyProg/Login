# Login REST API

A RESTful authentication API built with **Django** and **Django REST Framework**. This project provides user registration, email verification, JWT-based authentication, user information retrieval, and password recovery.

The API is designed as a backend authentication service that can be integrated with web or mobile applications, including Flutter clients.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Authentication Flow](#authentication-flow)
- [API Endpoints](#api-endpoints)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [API Documentation](#api-documentation)
- [Testing](#testing)
- [Security Considerations](#security-considerations)
- [Future Improvements](#future-improvements)

## Overview

The Login REST API provides authentication and account-management functionality through HTTP endpoints.

It supports:

- Creating user accounts.
- Verifying email addresses using a one-time password (OTP).
- Authenticating users using username or email.
- Issuing JSON Web Tokens (JWT).
- Accessing authenticated user information.
- Requesting password-reset links.
- Resetting passwords using time-limited tokens.

The project uses Django's custom user model and Django REST Framework to handle authentication-related operations.


[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/shadyprog/login?utm_source=readme&utm_medium=badge)

[![Architecture diagram of shadyprog/login](https://gitdiagram.com/shadyprog/login/diagram.png)](https://gitdiagram.com/shadyprog/login?utm_source=readme&utm_medium=picture)


## Features



### User Registration

- Register using a username, email address, and password.
- Optional phone number.
- Unique email addresses and usernames.
- Password hashing before storing credentials.
- Accounts remain inactive until email verification.

### Email Verification

- Generate a five-digit numeric verification code.
- Store the verification code as a password hash.
- Set an expiration time of 10 minutes.
- Validate the submitted code before activating the account.
- Resend verification codes for inactive accounts.

### JWT Authentication

- Login using either username or email.
- Authenticate using a password.
- Generate access and refresh tokens.
- Protect authenticated endpoints using JWT Bearer authentication.
- Refresh access tokens using a refresh token.

### User Information

- Retrieve the authenticated user's information.
- Use JWT authentication to access protected user endpoints.

### Password Recovery

- Request a password-reset link through email.
- Generate a random password-reset token.
- Set a token expiration time of 30 minutes.
- Validate the reset token before changing the password.
- Require password confirmation.
- Clear the reset token after a successful password reset.

### API Documentation

- OpenAPI schema generation using `drf-spectacular`.
- Interactive Swagger UI.
- Documented request and response schemas for authentication endpoints.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Django | Web framework |
| Django REST Framework | REST API development |
| Simple JWT | JWT authentication |
| SQLite | Development database |
| Django Anymail | Email service integration |
| Mailtrap | Email testing and delivery integration |
| drf-spectacular | OpenAPI schema and Swagger documentation |
| Postman | API testing |

## Project Structure

```text
Login/
├── Jwttutorial/
│   ├── manage.py
│   ├── db.sqlite3
│   ├── mysite/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── asgi.py
│   │   └── wsgi.py
│   │
│   └── users/
│       ├── migrations/
│       ├── models.py
│       ├── serializer.py
│       ├── views.py
│       ├── urls.py
│       ├── tests.py
│       └── apps.py
│
├── postman/
├── requirements.txt
└── README.md
```

### Main Components

- `models.py`: Defines the custom user model and user profile.
- `serializer.py`: Handles request validation and serialization.
- `views.py`: Implements authentication and account-management logic.
- `urls.py`: Defines API endpoint routing.
- `tests.py`: Contains automated API tests.
- `settings.py`: Configures Django, REST Framework, JWT, database, email, and logging.

## Authentication Flow

### 1. Registration

The client sends registration data to the API.

```http
POST /api/register/
```

The account is created as inactive until email verification is completed.

### 2. Email Verification

The user submits their email address and the five-digit verification code.

```http
POST /api/verify-email/
```

If the code is valid and has not expired, the account becomes active.

### 3. Login

The user submits their username or email and password.

```http
POST /api/login/
```

After successful authentication, the API returns an access token and a refresh token.

### 4. Access Protected Endpoints

The client sends the access token in the Authorization header.

```http
Authorization: Bearer <access_token>
```

### 5. Refresh Access Token

When the access token expires, the client can request a new one using the refresh token.

```http
POST /api/token/refresh/
```

### 6. Password Recovery

The user requests a password-reset link, receives a tokenized link by email, and submits a new password with confirmation.

The reset token expires after 30 minutes and is cleared after successful use.

## API Endpoints

All API endpoints are prefixed with `/api/`.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/register/` | Register a new user |
| POST | `/api/verify-email/` | Verify email using OTP |
| POST | `/api/resend_otp/` | Resend email verification code |
| POST | `/api/login/` | Login and obtain JWT tokens |
| POST | `/api/token/` | Obtain JWT tokens using Simple JWT |
| POST | `/api/token/refresh/` | Refresh an access token |
| GET | `/api/userinfo/` | Retrieve authenticated user information |

### Password Recovery

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/forgot_password/` | Request a password-reset link |
| POST | `/api/reset_password/<token>` | Reset password using a token |

### Development

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/dev/otp-logs/` | View OTP logs in development mode |

The OTP logs endpoint is intended for development and should not be exposed in production.

## Example Requests

### Register

```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "phone_number": "+201012345678"
}
```

The phone number is optional.

### Verify Email

```json
{
  "email": "john@example.com",
  "code": "04821"
}
```

The verification code must contain exactly five digits.

### Login

Login using a username:

```json
{
  "username": "john_doe",
  "password": "SecurePass123"
}
```

Or login using an email address:

```json
{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

The client must provide either `username` or `email`, not both.

### Forgot Password

```json
{
  "email": "john@example.com"
}
```

### Reset Password

```json
{
  "password": "NewSecurePass123",
  "confirmPassword": "NewSecurePass123"
}
```

The reset token is provided in the URL path.

## Installation and Setup

### Prerequisites

- Python
- Git
- pip
- A Mailtrap account for email integration

### 1. Clone the Repository

```bash
git clone https://github.com/shadyProg/Login.git
cd Login
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

On Linux or macOS:

```bash
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create the environment file used by your Django settings and configure the required email credentials.

See the [Environment Variables](#environment-variables) section.

### 5. Apply Database Migrations

```bash
cd Jwttutorial
python manage.py migrate
```

### 6. Create a Superuser

```bash
python manage.py createsuperuser
```

### 7. Run the Development Server

```bash
python manage.py runserver
```

The API will be available at:

```text
http://127.0.0.1:8000/
```

## Environment Variables

The project uses `django-environ` to load environment variables.

The current settings reference the following email configuration variables:

```env
MAILTRAP_API_TOKEN=your_mailtrap_api_token
MAILTRAP_SANDBOX_ID=your_mailtrap_sandbox_id

EMAIL_HOST_USER=your_email_host_user
EMAIL_HOST_PASSWORD=your_email_host_password
```

These values must be configured with valid credentials for the selected Mailtrap setup.

Do not commit real credentials, API tokens, or secret keys to GitHub.

## API Documentation

Interactive API documentation is available through Swagger UI.

After starting the development server, open:

```text
http://127.0.0.1:8000/api/docs/
```

The OpenAPI schema is available at:

```text
http://127.0.0.1:8000/api/schema/
```

Swagger UI allows developers to inspect endpoints, view request and response schemas, and test API requests.

## Testing

Run the Django test suite from the project directory:

```bash
cd Jwttutorial
python manage.py test
```

The test suite covers authentication-related functionality, including registration, login, email verification, and password-reset scenarios.

API endpoints can also be tested using Postman.

## Security Considerations

This project implements several authentication security practices:

- Passwords are stored using Django's password-hashing utilities.
- Email verification codes are stored as hashes.
- Verification codes have a limited lifetime.
- Password-reset tokens expire.
- Reset tokens are cleared after successful password changes.
- JWT authentication is used to protect authenticated endpoints.
- Inactive accounts cannot log in.

### Important Before Production

The current repository is a development project and requires additional security hardening before production deployment.

- Move the Django `SECRET_KEY` to an environment variable and rotate it if it has been exposed.
- Set `DEBUG = False` in production.
- Configure `ALLOWED_HOSTS` with trusted hostnames only.
- Remove the SQLite database and generated Python cache files from version control.
- Never expose OTP log files or verification codes publicly.
- Configure rate limiting for registration, login, OTP verification, OTP resend, and password recovery.
- Ensure email verification codes are actually delivered through a configured email service.
- Use HTTPS in production.
- Review JWT token lifetimes and refresh-token rotation settings.
- Use a production database such as PostgreSQL.
- Apply Django's deployment security checklist before deployment.

## Future Improvements

- Complete and test email delivery for registration OTP.
- Add OTP attempt limits and resend cooldowns.
- Improve password-reset validation and error handling.
- Add stronger password validation using Django's password validators.
- Add refresh-token rotation and token blacklisting support.
- Add comprehensive automated tests for all authentication flows.
- Add production-ready database configuration.
- Add Docker support for consistent development and deployment.
- Add CI workflows for automated testing and code quality checks.

## License

No license has currently been specified for this repository.

If you intend to distribute or reuse this project publicly, consider adding an appropriate open-source license.

---

Developed by [Shady Ahmed](https://github.com/shadyProg).



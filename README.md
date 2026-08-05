# Productivity App Backend API

A secure Flask-based RESTful API for a productivity application with full authentication and user-owned notes management.

## Project Description

This backend API provides a complete authentication system and note management functionality for a productivity application. Built with Flask, SQLAlchemy, and session-based authentication, it offers:

- **User Authentication**: Registration, login, logout, and session management
- **Secure Password Storage**: Passwords hashed with Flask-Bcrypt
- **Note Management**: Full CRUD operations for user-specific notes
- **Pagination**: Index routes with pagination support
- **Access Control**: Users can only access their own notes
- **Search Functionality**: Search notes by title or content
- **RESTful API**: Clean, consistent API design following REST conventions

## Installation

### Prerequisites
- Python 3.8.13+
- Pipenv

### Setup

1. Clone the repository:
```bash
git clone <your-repo-url>
cd productivity-app-backend
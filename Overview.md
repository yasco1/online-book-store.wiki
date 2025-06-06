# Online Book Store

## Overview

This is a simple online book store application. The application allows anyone to register, Only users are allowed to browse books, add reviews to the books, add read other users' reviews.

## Technologies

- Django
- DRF (Django rest framework)
- Simple JWT
- Sqllite

## Features

-   User registration.
-   Browse books.
-   Search for books by title.
-   View detailed book information
-   Add Reviews to a specific book.
-   View other users' reviews on any book.

## Installation

### Setup

1. Clone the repository

```bash
git clone [repository URL]
cd online-book-store
```

2. Install dependencies

```bash
python3 -m venv venv
python3 -m pip install -r requirements.txt
```

3. Environment setup

```bash
# Create .env file in the OnlineBookStore directory
touch OnlineBookStore/.env
```

Use environment.example as a refrence for environment variables:

4. Run the application

```bash
python3 manage.py runserver
```

## Project Structure

```
online-book-store/
├── accounts/
├── core/
├── OnlineBookStore/
├── store/
├── venv/
├── static_cdn/
├── media_cdn/
├── manage.py
├── .gitignore
├── requirements.txt
├── db.sqlite3
└── README.md
```

## Testing

For testing run

```bash
python3 manage.py test [accounts | store]
```


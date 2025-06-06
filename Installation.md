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
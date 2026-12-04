# Backend Project

Simple Flask backend project for my Maestro course.

## Setup

First, create a virtual environment for the project:

```bash
python3 -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

Then install the required packages:

```bash
pip install -r requirements.txt
```

This installs everything needed to run the project.

## Environment Variables

This project uses environment variables to store settings needed for the app to run.

Before running the app:

1. Copy `.env.example` and rename the copy to `.env`.
2. Open `.env` and fill in your own values.
3. Keep your `.env` file private and don't upload it to GitHub.

The app uses these environment variables:

| Variable | Purpose | Example |
|---|---|---|
| `SECRET_KEY` | Used for Flask security. | `replace-with-your-own-secret` |
| `DATABASE_URL` | Tells the app which database to use. | `sqlite:///dev.db` |

Example `.env` file:

```env
SECRET_KEY=replace-with-your-own-secret
DATABASE_URL=sqlite:///dev.db
```

Make sure to use your own secret key instead of the example value.

## Database Migrations

After setting up the project and installing the requirements, run this command to create the database tables:

```bash
flask --app "camp:create_app()" db upgrade
```

You should run this when setting up the project for the first time and whenever new migrations have been added.

The migration files are already included in the project, so you don't need to create new ones just to get the database set up.

## Run with Docker Compose
Create .env

Copy .env.example to .env and fill in values:

SECRET_KEY=your-secret-key
JWT_SECRET_KEY=your-jwt-secret-key
JWT_LIFETIME_SECONDS=3600
POSTGRES_USER=hiking_user
POSTGRES_PASSWORD=your-db-password
POSTGRES_DB=hiking_db
DATABASE_URL=postgresql+psycopg://hiking_user:your-db-password@db:5432/hiking_db

## Build and start the stack

From the project root:

docker compose up --build

## Run database migrations inside the container

In another terminal:

docker compose exec web flask db upgrade

## Verify the API is up

curl -i http://localhost:5001/health
You should see a JSON body like:

{"status": "ok"}
 ## Test auth and trails

Register a user:

curl -i -X POST http://localhost:5001/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
Log in to get a token:

curl -i -X POST http://localhost:5001/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
List your trails (replace YOUR_TOKEN_HERE with the JWT from the login response):

curl -i -X GET http://localhost:5001/trails \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"


  ## How to test the deployed API


Base URLs:


Local (Docker): http://localhost:5001
Production (Render): https://hiking-trails-api.onrender.com

Use the same paths and payloads for both.


Health check

Bash
curl -i BASE_URL/health
Expected:


200 OK
Body: {"status": "ok"}
Register

Bash
curl -i BASE_URL/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "tester@example.com",
    "password": "TrailPass2"
  }'
Expected:


201 CREATED
JSON with id, email, created_at
Login

Bash
curl -i BASE_URL/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "tester@example.com",
    "password": "TrailPass2"
  }'
Expected:


200 OK
JSON with token field (JWT)

Copy the token value.

Create trail (authenticated)

Bash
curl -i BASE_URL/trails \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "name": "API Test Trail",
    "distance_miles": 5.5,
    "difficulty": "moderate",
    "description": "Created via curl"
  }'
Expected:


201 CREATED
JSON with id, user_id, and the trail fields
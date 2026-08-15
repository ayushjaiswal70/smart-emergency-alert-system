# Smart Emergency Alert System

## Deploy on Render

1. Upload this project to a GitHub repository.
2. In Render, create a new Web Service from the repository.
3. Build command:
   pip install -r requirements.txt
4. Start command:
   gunicorn app:app
5. Add a SECRET_KEY environment variable in Render.
6. Deploy and open the generated HTTPS URL.

## Important
The current project uses SQLite (`emergency.db`). For a production application with persistent data across redeploys/instances, use a persistent disk or move the database to PostgreSQL.

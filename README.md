# LinkMe | Skill-based job recommendations

LinkMe ranks job openings against the skills on a candidate's profile. Candidates can also search listings and filter the results. The application uses Flask, MySQL and scikit-learn.

## How matching works

The [job blueprint](app/blueprints/job/job.py) turns the required skills from job listings into TF-IDF vectors. It transforms a candidate's skills with the same vocabulary and compares the vectors using cosine similarity.

For example, a profile listing Python and Flask should match an opening that asks for both more closely than one asking only for Java. A score reflects vocabulary overlap. It cannot measure experience, and it can miss equivalent skills written differently.

## Run locally

Use Python 3.10 or 3.11 and MySQL. The Flask-MySQLdb driver may require a compiler, pkg-config and MySQL client development headers.

```sh
git clone https://github.com/0ZEUS01/LinkMe-Job-Recommendation-Website.git
cd LinkMe-Job-Recommendation-Website
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
```

**Data loss warning.** [LinkMe_db.sql](LinkMe_db.sql) drops and recreates the LinkMe database. Only run it on a disposable local MySQL instance after reviewing the script. Changing `MYSQL_DB` does not change this SQL file.

```sh
mysql -u root -p < LinkMe_db.sql
```

Set `MYSQL_USER` and `MYSQL_PASSWORD` in your shell for an application account with access to LinkMe. The host defaults to localhost. Override it with `MYSQL_HOST` if necessary. Configure `MAIL_USERNAME` and `MAIL_PASSWORD` for password recovery through Gmail SMTP. Keep credentials out of Git.

```sh
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
python -m flask --app 'app:create_app()' run
```

Open http://localhost:5000. The command generates a fresh development session key. Reuse the same private key across restarts if sessions need to persist.

## Try the recommendations

Use synthetic profile data and at least two job listings with different required skills. Change the profile skills and compare the ranking. An empty database needs reference data and jobs before this test makes sense.

Review [InsertionsInGC.sql](InsertionsInGC.sql) and the [spreadsheet importer](insert_jobs.py) before loading sample data. The importer reads [Job opportunities.xlsx](Job%20opportunities.xlsx) from the working directory.

## Explore the code

- [Application factory](app/__init__.py) registers blueprints and configures the database, email and uploads.
- [Profiles](app/blueprints/profile/profile.py) handles candidate details and profile images.
- [Authentication](app/blueprints/auth/auth.py) handles accounts and password recovery.
- [Administration](app/blueprints/admin/admin.py) contains the admin routes.

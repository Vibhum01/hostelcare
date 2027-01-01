# HostelCare

[Live demo](https://hostelcare-zeur.onrender.com/)

The free Render service may take a moment to start after inactivity. Demo data and uploaded files may reset.

HostelCare is a web app for reporting and managing hostel complaints. Students can submit an issue with their room number, track its progress, and leave feedback after it is resolved. Hostel staff can review complaints, and administrators can prioritize them and update their status.

## Features

| Role | What you can do |
| --- | --- |
| Student | Register and sign in, submit categorized complaints with an optional PNG, JPG, JPEG, or WebP image, track your own complaints, and leave a rating and feedback after resolution. |
| Hostel staff | Sign in to a dashboard that lists submitted complaints. |
| Administrator | Search by student name or email, filter by status, category, or priority, sort complaints, update status and priority, view complaint and feedback summaries, and export records to Excel or PDF. |

Complaints move through **Pending**, **In Progress**, and **Resolved**. When Gmail SMTP is configured, HostelCare attempts to send an email on submission and when the status changes.

## Local setup

You'll need Python 3, pip, and Git.

1. Clone the repository and create a virtual environment.

   ```sh
   git clone https://github.com/Vibhum01/hostelcare.git
   cd hostelcare
   python -m venv .venv
   ```

2. Activate the environment and install dependencies.

   **Windows PowerShell**

   ```powershell
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

   **macOS or Linux**

   ```sh
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```

3. Generate a session secret and create a `.env` file in the repository root.

   ```sh
   python -c "import secrets; print(secrets.token_hex(32))"
   ```

   Replace the example values with the generated secret and your own credentials. The app supports three preconfigured staff accounts. Student accounts are created through the registration page.

   ```dotenv
   FLASK_SECRET_KEY=replace-with-generated-secret
   ADMIN_USERNAME=admin
   ADMIN_PASSWORD=replace-with-admin-password
   MEMBER1_USERNAME=member1
   MEMBER1_PASSWORD=replace-with-member1-password
   MEMBER2_USERNAME=member2
   MEMBER2_PASSWORD=replace-with-member2-password
   MEMBER3_USERNAME=member3
   MEMBER3_PASSWORD=replace-with-member3-password
   ```

   For email notifications, also set `GMAIL_ADDRESS` and `GMAIL_APP_PASSWORD` in `.env`. Leave them unset to run without email.

4. Start the Flask development server.

   ```sh
   python app.py
   ```

   Open [http://127.0.0.1:5000](http://127.0.0.1:5000). The app creates the SQLite database `hostel.db` on startup and saves uploaded images under `static/uploads/`.

## Try it out

1. Register at `/student/register` and submit a complaint.
2. Sign in at `/admin/login` with the configured admin credentials, then set the complaint to **Resolved**.
3. Return to the student dashboard and submit a rating and feedback. The staff dashboard is available through `/member/login`.

## Stack

Python, Flask, Jinja templates, and SQLite. Excel exports use openpyxl and PDF exports use ReportLab.

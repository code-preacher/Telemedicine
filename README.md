# Telemedicine System

Connects patients with doctors online through chat.

## Features

- Patients register, browse doctors by specialization and chat with them
- Doctors reply to patients from their own dashboard
- Admins manage doctors, specializations and users

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables
- Chart.js

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Telemedicine.git
   ```
3. Extract this archive into the folder that contains it. It holds the CSS, JavaScript, image or other asset files: `extract_here.zip`.
4. Create a MySQL database named `telemedicine` and import `sql/telemedicine.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/Telemedicine/`.

## Database tables

`chat`, `doctor`, `login`, `specialization`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `api/` | API file |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `doctor/` | Doctor pages |
| `library/` | Helper functions |
| `sql/` | Database file |
| `user/` | User pages |

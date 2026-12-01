# College Techfest Website

A dynamic college technical-festival website built using **PHP, MySQL, HTML, CSS, and JavaScript**. The website helps students explore techfest events, register for competitions, and view festival updates. An admin can manage events and registrations.

## Features

### Student / Visitor
- View the techfest homepage and festival details.
- Browse upcoming events and their descriptions.
- View event date, time, venue, and participation details.
- Register for an event using a registration form.
- View contact and FAQ information.

### Admin
- Secure admin login and logout.
- Add, edit, and delete events.
- View submitted event registrations.
- View registration details and manage records.

> The admin panel and student-facing pages should be protected with server-side validation and appropriate access checks.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 / Bootstrap | Styling and responsive layout |
| JavaScript | Client-side interactions and validation |
| PHP | Server-side logic |
| MySQL | Database |
| XAMPP | Local development environment |

## Project Folder Structure

```text
College-techfest-website/
├── index.php
├── events.php
├── event-details.php
├── register.php
├── about.php
├── contact.php
├── config/
│   └── db.php
├── admin/
│   ├── login.php
│   ├── logout.php
│   ├── dashboard.php
│   ├── events/
│   │   ├── index.php
│   │   ├── add.php
│   │   ├── edit.php
│   │   └── delete.php
│   └── registrations/
│       └── index.php
├── includes/
│   ├── header.php
│   ├── footer.php
│   └── auth.php
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
├── database/
│   └── schema.sql
└── README.md
```

## Setup and Installation

1. Install **XAMPP** and start Apache and MySQL.
2. Clone or download this repository.
3. Place the project folder inside XAMPP's `htdocs` directory.
4. Open phpMyAdmin at `http://localhost/phpmyadmin`.
5. Create a database named `college_techfest`.
6. Import `database/schema.sql` into that database.
7. Open `config/db.php` and update the database credentials if required.
8. Visit `http://localhost/College-techfest-website/` in your browser.

## Database Configuration

Update `config/db.php` with your local MySQL details:

```php
<?php
$host = "localhost";
$username = "root";
$password = "";
$database = "college_techfest";

$conn = new mysqli($host, $username, $password, $database);

if ($conn->connect_error) {
    die("Database connection failed: " . $conn->connect_error);
}

$conn->set_charset("utf8mb4");
?>
```

## Development Tasks

### Phase 1 — Planning and Setup
- [ ] Finalize website pages and design.
- [ ] Set up XAMPP, PHP, and MySQL.
- [ ] Create the project folder structure.
- [ ] Create the MySQL database and import the schema.
- [ ] Test the PHP-to-MySQL connection.

### Phase 2 — Frontend
- [ ] Build the homepage with techfest name, banner, and highlights.
- [ ] Create the events listing page.
- [ ] Create the event details page.
- [ ] Build About, Contact, and FAQ sections.
- [ ] Make the website responsive for mobile and desktop.

### Phase 3 — Student Features
- [ ] Create the event registration form.
- [ ] Validate required fields in JavaScript and PHP.
- [ ] Save registrations in MySQL using prepared statements.
- [ ] Show a clear success or error message after submission.
- [ ] Prevent duplicate registrations for the same event and email.

### Phase 4 — Admin Features
- [ ] Create admin login and logout.
- [ ] Protect admin pages using PHP sessions.
- [ ] Build the admin dashboard.
- [ ] Add, edit, and delete events.
- [ ] Display and review event registrations.

### Phase 5 — Testing and Deployment
- [ ] Test every form and page.
- [ ] Test invalid input and duplicate registration cases.
- [ ] Check database queries and error handling.
- [ ] Test on mobile, tablet, and desktop.
- [ ] Remove development-only error output and prepare deployment.
- [ ] Add screenshots to this README.
- [ ] Push the completed project to GitHub.

## Security Checklist

- Use PHP prepared statements for all user-provided database values.
- Hash admin passwords with `password_hash()` and verify with `password_verify()`.
- Validate and sanitize input on the server.
- Escape output with `htmlspecialchars()` to reduce XSS risk.
- Regenerate the session ID after a successful admin login.
- Add CSRF protection to forms that create, update, or delete data.
- Do not commit production passwords or secrets to GitHub.

## Future Improvements

- Email confirmation after event registration.
- QR-code based entry passes.
- Online payment integration, if required.
- Event attendance tracking.
- Search, filters, and registration reports.

## License

This project is intended for educational and college project use. Add a license file if you plan to distribute it publicly.

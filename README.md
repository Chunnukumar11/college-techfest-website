# 🎓 College TechFest Website

**A Collaborative Web Development Project**

A modern, responsive, and interactive website designed to showcase a college technical festival. The platform allows students to explore technical events, view fest schedules, learn about activities, and register for different competitions.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Website Features](#-website-features)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Team Activities and Task Plan](#-team-activities-and-task-plan)
- [Database Design](#-database-design)
- [How to Run the Project](#-how-to-run-the-project)
- [GitHub Team Workflow](#-github-team-workflow)
- [Testing Checklist](#-testing-checklist)
- [Team Responsibilities](#-team-responsibilities)
- [Contribution Guidelines](#-contribution-guidelines)
- [Future Improvements](#-future-improvements)
- [Project Status](#-project-status)
- [Project Links](#-project-links)
- [Acknowledgement](#-acknowledgement)

---

## 🚀 Project Overview

The **College TechFest Website** is a team-based web development project created to provide a centralized online platform for a college technical festival.

The website helps students and visitors access important information about the festival, including upcoming events, event schedules, registration details, photo galleries, and contact information.

The project focuses on building a modern and user-friendly interface while practising collaborative software development using Git and GitHub.

The website follows a modern visual design with:

- Dark navy background.
- Lime green accent colours.
- Clean and readable typography.
- Responsive navigation.
- Interactive event cards.
- Smooth scrolling and animations.
- Mobile-friendly layouts.

The project also demonstrates teamwork, task management, version control, testing, and software documentation.

## 🎯 Project Objectives

The main objectives of this project are:

1. Develop a professional and responsive college fest website.
2. Provide complete information about technical and non-technical events.
3. Allow students to explore events and registration details.
4. Display the fest schedule in an organized format.
5. Practise HTML, CSS, and JavaScript development.
6. Understand Git and GitHub version control.
7. Learn collaborative development through branches and pull requests.
8. Practise task assignment, issue tracking, and project monitoring.
9. Understand database design and future backend integration.
10. Test the website across different devices and browsers.

## ✨ Website Features

| Feature | Description |
|---|---|
| Home / Hero | Displays fest name, tagline, date, venue, and call-to-action. |
| About | Provides information about the technical festival. |
| Events | Displays technical and non-technical event details. |
| Schedule | Shows event timings and festival activities. |
| Registration | Allows participants to submit their details. |
| Gallery | Displays festival photos and highlights. |
| Contact | Provides organizer contact information and enquiry options. |
| Navigation | Responsive navigation for easy website access. |
| Footer | Includes college details, useful links, and social media links. |

*Note: Features will be updated as development progresses.*

## 💻 Technology Stack

### Frontend Technologies

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Styling, layouts, animations, and responsiveness |
| JavaScript | Interactive elements and form validation |
| Git | Version control |
| GitHub | Repository hosting and team collaboration |
| Visual Studio Code | Code editor |

### Optional Backend Technologies

The following technologies may be introduced if the project is extended into a full-stack application.

| Technology | Purpose |
|---|---|
| PHP | Server-side development |
| MySQL | Database management |
| Apache / XAMPP | Local server environment |

## 📁 Project Structure

The initial frontend project follows this structure:

```text
college-techfest-website/
│
├── index.html
├── README.md
│
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── css/
│   ├── style.css
│   └── responsive.css
│
├── js/
│   ├── main.js
│   └── validation.js
│
├── pages/
│   ├── events.html
│   ├── schedule.html
│   └── contact.html
│
└── docs/
    ├── project-plan.md
    ├── meeting-notes.md
    └── database-design.md
```

*The actual repository structure should be updated according to the files implemented by the team.*

## 📋 Team Activities and Task Plan

The project is divided into different development phases to ensure proper planning, execution, and monitoring.

| Phase | Activity | Expected Output |
|---|---|---|
| 1 | Project Planning | Project objectives and requirements |
| 2 | Research | Design references and ideas |
| 3 | UI/UX Design | Website layout and wireframes |
| 4 | Repository Setup | GitHub repository and team access |
| 5 | Frontend Development | HTML page structure |
| 6 | Website Styling | CSS design and responsive layouts |
| 7 | Interactivity | JavaScript functionality |
| 8 | Database Planning | Database schema and relationships |
| 9 | Integration | Merging team members' code |
| 10 | Testing | Bug fixing and quality checking |
| 11 | Deployment | Published website |
| 12 | Presentation | Final project demonstration |

### Suggested GitHub Issues

The following tasks can be created as GitHub Issues:

- [Planning] Finalize website requirements.
- [Design] Prepare homepage wireframe.
- [Frontend] Create responsive navigation.
- [Frontend] Build Home and About sections.
- [Frontend] Create event cards.
- [Frontend] Add fest schedule.
- [Frontend] Build registration form.
- [Testing] Test mobile and desktop layouts.
- [Documentation] Update README and project report.
- [Deployment] Publish the website.

Recommended labels:

`planning` `design` `frontend` `backend` `database` `testing` `documentation` `deployment`

## 🗄️ Database Design

### Database Overview

The initial website can work using HTML, CSS, and JavaScript without a database.

However, a MySQL database can be integrated in the future to store participant registrations, event details, schedules, and contact enquiries.

**Proposed Database Name:**

`college_techfest`

### Proposed Database Tables

| Table | Purpose |
|---|---|
| users | Stores admin and organizer accounts |
| events | Stores technical and non-technical event information |
| registrations | Stores participant registration details |
| schedule | Stores event dates, timings, and venues |
| contact_messages | Stores website enquiries |

### Database Relationships

- One event can have multiple registrations.
- Each registration belongs to one event.
- One event can have multiple schedule entries.
- Admin users can manage events and schedules.
- Contact messages are stored independently.

### Database Schema (MySQL)

```sql
CREATE DATABASE IF NOT EXISTS college_techfest;

USE college_techfest;

CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('admin', 'organiser')
        DEFAULT 'organiser',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE events (
    event_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    description TEXT,
    category VARCHAR(80),
    venue VARCHAR(150),
    event_date DATE,
    capacity INT,
    status ENUM('draft', 'published', 'completed')
        DEFAULT 'draft',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE registrations (
    registration_id INT AUTO_INCREMENT PRIMARY KEY,
    event_id INT NOT NULL,
    participant_name VARCHAR(120) NOT NULL,
    email VARCHAR(150) NOT NULL,
    phone VARCHAR(20),
    college VARCHAR(150),
    registered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('pending', 'confirmed', 'cancelled')
        DEFAULT 'pending',
    FOREIGN KEY (event_id)
        REFERENCES events(event_id)
        ON DELETE CASCADE,
    UNIQUE KEY uq_event_participant_email (event_id, email)
);

CREATE TABLE schedule (
    schedule_id INT AUTO_INCREMENT PRIMARY KEY,
    event_id INT NOT NULL,
    start_time DATETIME NOT NULL,
    end_time DATETIME NOT NULL,
    venue VARCHAR(150),
    FOREIGN KEY (event_id)
        REFERENCES events(event_id)
        ON DELETE CASCADE
);

CREATE TABLE contact_messages (
    message_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(120) NOT NULL,
    email VARCHAR(150) NOT NULL,
    subject VARCHAR(180),
    message TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

*The database schema is a proposed design and should be implemented only when the backend is developed.*

### Sample SQL Operations

```sql
-- Insert a new event
INSERT INTO events
(title, description, category, venue, event_date, capacity, status)
VALUES
('Web Development Challenge',
 'Build a responsive website within the given time.',
 'Technical',
 'Computer Lab 1',
 '2026-12-15',
 50,
 'published');

-- Display all published events
SELECT *
FROM events
WHERE status = 'published';

-- Display participant registrations with event names
SELECT
    r.registration_id,
    r.participant_name,
    r.email,
    e.title AS event_name,
    r.status
FROM registrations r
JOIN events e
ON r.event_id = e.event_id;
```

### Database Security

- Never upload database passwords or secret credentials to GitHub.
- Use prepared statements for database queries.
- Store passwords using secure password hashing.
- Validate user input on the server side.
- Protect admin pages using authentication and authorization.
- Avoid collecting unnecessary personal information.

## ⚙️ How to Run the Project

### Prerequisites

Before running the project, install:

- Git
- Visual Studio Code
- Google Chrome or another modern browser
- VS Code Live Server extension (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/USERNAME/college-techfest-website.git
```

### Step 2: Open the Project Folder

```bash
cd college-techfest-website
```

### Step 3: Open in Visual Studio Code

```bash
code .
```

### Step 4: Run the Website

Open `index.html` in your browser.

Alternatively, right-click `index.html` in VS Code and select **Open with Live Server**.

The website will open in your default browser.

### Optional PHP/MySQL Setup

If a backend is implemented:

1. Install XAMPP.
2. Start Apache and MySQL.
3. Place the project inside the `htdocs` directory.
4. Create the `college_techfest` database.
5. Import the database schema.
6. Configure the database connection locally.
7. Open the project using:

```text
http://localhost/college-techfest-website/
```

## 🔄 GitHub Team Workflow

GitHub is used to manage source code, track contributions, and collaborate with team members.

### 1. Clone the Repository

```bash
git clone https://github.com/USERNAME/college-techfest-website.git

cd college-techfest-website
```

### 2. Create a New Branch

Each team member should create a separate branch for their assigned task.

```bash
git checkout -b feature/homepage
```

Example branch names:

```text
feature/event-cards
feature/registration-form
feature/responsive-navigation
fix/mobile-layout
docs/update-readme
```

### 3. Add and Commit Changes

```bash
git add .

git commit -m "Add responsive homepage layout"
```

### 4. Push Changes to GitHub

```bash
git push -u origin feature/homepage
```

### 5. Create a Pull Request

1. Open the GitHub repository.
2. Select Compare & Pull Request.
3. Add a description of the changes.
4. Link the related GitHub Issue.
5. Request a review from another team member.
6. Merge the changes into the main branch after approval.

### 6. Update the Local Repository

Before starting a new task, update your local main branch.

```bash
git checkout main

git pull origin main
```

**Important:** Team members should avoid directly modifying the main branch. Use separate branches and pull requests to maintain code quality.

## 🧪 Testing Checklist

The following checklist is used to verify the website before final submission.

- [ ] Website opens without errors.
- [ ] Navigation links work correctly.
- [ ] Website layout is responsive.
- [ ] Website works on mobile, tablet, and desktop.
- [ ] Images load correctly.
- [ ] Buttons and call-to-action links work.
- [ ] Registration form validates user input.
- [ ] Event information is displayed correctly.
- [ ] Schedule information is accurate.
- [ ] No broken links or missing assets.
- [ ] Browser console has no unexpected errors.
- [ ] Backend registration works correctly (if implemented).
- [ ] Database handles invalid and duplicate registrations (if implemented).
- [ ] No passwords or secret credentials are committed.

## 👥 Team Responsibilities

Each team member will be assigned specific responsibilities to ensure smooth project development.

| Role | Responsibilities |
|---|---|
| Project Coordinator | Planning, task assignment, meetings, and project monitoring |
| UI/UX Designer | Website layout, colour selection, wireframes, and user experience |
| Frontend Developer | HTML, CSS, JavaScript, and responsive design |
| Backend / Database Developer | Server-side development and database management (if implemented) |
| Tester / Documentation Lead | Testing, bug reporting, README, and project documentation |

*Team members and their assigned roles should be added according to the actual team.*

## 🤝 Contribution Guidelines

All team members should follow these guidelines:

1. Select or get assigned a GitHub Issue before starting work.
2. Create a separate branch for every major task.
3. Write clean and understandable code.
4. Use meaningful commit messages.
5. Test changes before creating a pull request.
6. Review other team members' contributions.
7. Avoid overwriting another member's work.
8. Update documentation whenever project features change.
9. Never commit passwords, API keys, or private information.
10. Communicate regularly with the team.

## 🔮 Future Improvements

The following features can be added in future versions:

- Admin dashboard for managing events.
- Online registration with database integration.
- Search and filter functionality for events.
- Email confirmation after registration.
- QR-code-based participant check-in.
- Event capacity management.
- Registration analytics and reports.
- Live fest announcements.
- Improved accessibility and performance.
- Custom domain and cloud deployment.

## 📊 Project Status

**Current Status:** In Progress

**Current Phase:** Planning and Initial Repository Setup

The project is being developed collaboratively. Features, documentation, and testing activities will be updated as development progresses.

## 🔗 Project Links

- **GitHub Repository:** https://github.com/USERNAME/college-techfest-website
- **Live Website:** To be added after deployment.
- **Project Board:** To be added.
- **Design Reference:** To be added if Figma or another design tool is used.

## 🙏 Acknowledgement

This project is developed as a collaborative learning activity to understand practical web development and software project management.

We would like to acknowledge our faculty members and teammates for their guidance, support, and contributions throughout the project.

Every team member contributes to planning, designing, development, testing, documentation, and final presentation.

---





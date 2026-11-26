# EduConnect – Smart Student Learning Platform

A responsive, multi-page frontend college project inspired by UN SDG 4 (Quality Education).

## Folder structure

```text
EduConnect/
├── index.html
├── courses.html
├── materials.html
├── quiz.html
├── dashboard.html
├── login.html
├── register.html
├── about.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── app.js
└── README.md
```

## Run the website

1. Extract `EduConnect.zip`.
2. Open the `EduConnect` folder in Visual Studio Code.
3. Install the **Live Server** extension if you do not already have it.
4. Right-click `index.html` and choose **Open with Live Server**.
5. Use the navigation bar to open the other pages.

You can also double-click `index.html` to open it in a browser. Live Server is recommended while editing.

## Working features

- Responsive navigation and shared footer across all pages.
- Courses: search, category filters and enroll buttons.
- Study Materials: search, subject filters, resource-type filter and links to external learning resources.
- Quiz: multiple-choice questions, answer selection, scoring, result screen and retry.
- Dashboard: enrolled courses, quiz attempts and best score.
- Registration and login demo using browser localStorage.
- Contact form confirmation (demo only).

## Important project limitations

This is a frontend-only demonstration. Data is stored in the browser using `localStorage`; it is not a secure authentication system and does not sync between devices. Do not use a real or reused password. The contact form does not send email. A real deployment would need a backend, database, secure password hashing and a server-side contact endpoint.

External study links open their original websites. EduConnect does not host those resources.

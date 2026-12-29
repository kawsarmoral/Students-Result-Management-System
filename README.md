# EduResult Pro — Student Result Management System

EduResult Pro is a responsive browser-based result management website with two portals in one application: **Teacher Portal** and **Student Portal**. It is built with HTML, CSS and Vanilla JavaScript for GitHub Pages.

## Live view

After publishing with GitHub Pages, open:

 https://kawsarmoral.github.io/Students-Result-Management-System/

## Demo login

| Portal | Username | Password |
|---|---|---|
| Teacher Portal | `teacher` | `Teacher@2026` |
| Student Portal | `student` | `Student@2026` |

These are demonstration credentials and are visible in the frontend source. Do not use them to protect confidential information.

## Teacher Portal
- Add student records and create student login accounts.
- Manage subjects, full marks and pass marks.
- Create examinations and publish or unpublish results.
- Enter and update subject-wise marks.
- Calculate grades, GPA and pass/fail status.
- Review result summaries and export CSV reports.
- Publish notices for students.
- Download and restore JSON backups.

## Student Portal
- Separate student login and dashboard.
- View published results and subject-wise marks.
- View GPA, grade and pass/fail status.
- View and print a marksheet.
- View examination schedule and notices.
- View student profile information.

## Project files

```text
EduResult-Pro/
├── index.html
├── style.css
├── app.js
└── README.md
```

## Run locally
Download or clone the repository and open `index.html` in a modern browser. No build tools or package installation are needed.

## Deploy with GitHub Pages
1. Upload the project files to the root of a GitHub repository.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**.
4. Choose `main` and `/(root)`, then save.
5. Wait for GitHub Pages to publish the site.

## Data and security notice
This edition uses browser `localStorage`. Data remains in the current browser profile and does not sync between devices. Clearing browser data can remove records, so download backups regularly.

GitHub Pages is static hosting. This demo's login and role checks run in client-side JavaScript and can be inspected or bypassed. It is **not secure authentication** and must not be used for confidential student records or official results. Production use requires a secure backend, server-side authorization, password hashing and a database.

## Grade scale
A+ 80–100 (5.00), A 70–79 (4.00), A- 60–69 (3.50), B 50–59 (3.00), C 40–49 (2.00), D 33–39 (1.00), F below 33 (0.00). GPA is the average of subject grade points; any failed subject makes the overall result Fail with GPA 0.00. Confirm your institution's official grading policy before use.

## Developer
**Kawsar Moral**  
Email: `kawsherahammad55@gmail.com`  
GitHub: https://github.com/kawsarmoral

## License
No specific open-source license has been assigned.

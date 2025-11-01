## 🧠 Unit–3 Assignment – GitHub Project Overview

### 📘 Introduction

This repository was created as part of the **Unit–3 Assignment** to demonstrate the use of **Git**, **GitHub**, and **GitHub Actions** for software project management and automation.

The project showcases:

* Repository setup and structure
* Issue tracking and milestones
* Automated workflows using GitHub Actions
* Documentation through Wiki and Pages

---

### 🗂️ Project Structure

```
unit3-assignment/
│
├── src/             → Source code files  
├── tests/           → Test scripts  
├── docs/            → Documentation files for GitHub Pages  
├── assets/          → Images or other static assets  
│
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── .github/workflows/python-test.yml
```

Each folder helps organize the project for clarity and scalability.

---

### ⚙️ GitHub Actions Workflow

A workflow file named **`python-test.yml`** was created inside:

```
.github/workflows/
```

This workflow:

1. Runs automatically on every **push to the main branch**.
2. Installs Python dependencies (if any).
3. Executes a small test script and displays “✅ Test executed successfully” in the logs.

This ensures automation and continuous integration for the project.

---

### 🌐 GitHub Pages Deployment

GitHub Pages was enabled in **Settings → Pages** with:

* **Branch:** `main`
* **Folder:** `/docs`

A simple project overview site is hosted at:
👉 [https://<your-username>.github.io/unit3-assignment](https://<your-username>.github.io/unit3-assignment)

---

### 🧩 Issues and Milestones

Three issues were created for tracking progress:

1. Add project documentation
2. Implement code formatting and testing
3. Setup GitHub Pages deployment

All three were grouped under a milestone named **“Unit–3 Project Completion”** to track overall progress.

---

### 📄 Commits and Best Practices

At least **three meaningful commits** were made following best practices:

* Clear, descriptive commit messages
* Logical grouping of changes
* Proper structure maintained across commits

Example commit messages:

* `Added initial project structure and README`
* `Configured GitHub Actions workflow`
* `Deployed project using GitHub Pages`

---

### 🧾 Conclusion

This project demonstrates the complete development lifecycle using GitHub features:

* Version control
* Continuous integration (CI)
* Issue and milestone tracking
* Project documentation and deployment

It helped in understanding professional software development workflows using **GitHub tools** effectively.



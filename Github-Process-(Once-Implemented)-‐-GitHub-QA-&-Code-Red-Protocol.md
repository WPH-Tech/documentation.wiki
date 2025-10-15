# 🧭 GitHub QA & Code Red Protocol  
**Version:** 1.0  
**Last Updated:** October 2025  
**Maintained by:** Dev & QA Team  

---

## 📘 Overview
This protocol defines how the **Dev** and **QA** teams handle development, testing, and emergency fixes now that the workflow is transitioning from **Sandbox** to **GitHub**.  

It covers:
- Daily QA workflow for enhancement or new feature tickets  
- Code Red workflow for urgent production issues  
- GitHub branch structure, communication flow, and rollback safety  

**Scope**
- **Frontend:** Webflow custom embeds and scripts  
- **Backend:** Project repositories that contain codes for forms (e.g., Get a Quote, Book a Test Drive, Teaser Page, Contact Form)

---

## 🧩 Repository & Branching Structure

**Recommended Branch Setup**

main → Production-ready code
staging → For QA testing and pre-release validation
feature/[ticket-number]-[short-title] → For new features or enhancements
hotfix/[issue-name] → For Code Red / urgent fixes

**Naming Conventions**
- Use lowercase and hyphens (`-`) for multi-word branches.  
  **Examples:**
  - `feature/56-teaser-form-validation`  
  - `hotfix/missing-dealer-validation`

**Branch Protection Rules**
- Only **Dev** can merge to `main`.  
- **QA** validates all PRs before merge.  
- Merges to `main` require at least **1 QA review approval**.  
- Direct commits to `main` are **not allowed**.

---

## 🧪 QA Workflow (Enhancements & New Features)

### 1. Ticket Creation  
- Each new feature or enhancement starts as a **ticket** in Notion or your tracking tool.  
- The ticket ID becomes part of the **branch name**.

### 2. Development  
- Dev creates a new branch from `staging`:  
  ```bash
  git checkout staging  
  git pull  
  git checkout -b feature/[ticket-number]-[short-title]

Dev implements the feature and commits changes with clear messages:
feat: added validation on teaser form  
fix: corrected dealer selection logic  


### 3. Push and Pull Request
Dev pushes the branch and opens a Pull Request (PR) to staging.
PR title format:
[FEATURE] Ticket #[number] - Short Description
Dev assigns QA as reviewer.

### 4. QA Testing

QA pulls the staging branch locally or tests via the staging deployment link.
QA verifies:
* Feature meets requirements
* No regression on related features
* Form validations and tracking work correctly
QA comments directly in the PR for any issues found.

### 5. Approval and Merge
* If QA passes, they approve the PR.
* Dev merges it into staging.
* When staging is stable and all approved features are ready, Dev merges staging → main.

### 6. Documentation
QA updates the Wiki > QA Test Logs page with:
* Ticket ID
* Test results
* Link to merged PR
* Notes or known issues


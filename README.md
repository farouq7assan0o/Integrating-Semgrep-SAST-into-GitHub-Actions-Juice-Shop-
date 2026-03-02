# Integrating Semgrep SAST into GitHub Actions (Juice Shop)

**Author:** Farouq Hassan
**Project:** OWASP Juice Shop
**Objective:** Integrate Static Application Security Testing (SAST) into CI/CD using Semgrep
**Platform:** GitHub Actions

📄 Source: 

---

# Step 1 — Clone the Repository

Cloned the Juice Shop repository locally:

```bash
git clone https://github.com/<your-username>/juice-shop.git
cd juice-shop
```

As shown on page 1 , this created a local copy of the full Juice Shop source code.

Terminal confirmed:

* Repository cloned successfully
* Switched into project directory
* Working on `master` branch

---

# Step 2 — Create GitHub Actions Workflow Directory

Created the required workflow folder:

```bash
mkdir -p .github/workflows
```

This directory is required for GitHub Actions to detect CI workflows.

(Shown on page 1 )

---

# Step 3 — Create Semgrep Workflow File

Created a new workflow YAML file:

```bash
nano .github/workflows/semgrep-sast.yml
```

(Shown in page 1 screenshot )

---

# Step 4 — Add Semgrep Workflow Configuration

Pasted the workflow configuration into `semgrep-sast.yml`.

This workflow:

* Triggers on every `push`
* Installs Semgrep
* Scans entire repository
* Prints results in GitHub Actions logs

(Described on page 2 )

Example configuration:

```yaml
name: Semgrep SAST

on:
  push:

jobs:
  semgrep-sast:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Install Semgrep
        run: pip install semgrep

      - name: Run Semgrep SAST
        run: semgrep --config=auto .
```

---

# Step 5 — Add, Commit, and Push Workflow

Staged the workflow:

```bash
git add .github/workflows/semgrep-sast.yml
```

Committed changes:

```bash
git commit -m "Add Semgrep SAST workflow"
```

Pushed to remote:

```bash
git push
```

As shown on page 2 :

* Push triggered first GitHub Actions run automatically.

---

# Step 6 — Trigger Additional Workflow Run

To test CI pipeline again:

Edited `README.md`:

```bash
nano README.md
```

Added a small change (comment).

Then:

```bash
git add README.md
git commit -m "Test workflow trigger"
git push
```

(Shown on pages 3–4 )

This triggered another GitHub Actions run automatically.

---

# Step 7 — Verify GitHub Actions Execution

From GitHub UI:

* Navigated to **Actions tab**
* Selected **Semgrep SAST workflow**
* Observed successful workflow runs

Page 5  shows:

* Workflow status: ✔ Success
* Job: `semgrep-sast`
* All steps completed:

  * Setup job
  * Checkout repository
  * Install Semgrep
  * Run Semgrep SAST
  * Complete job

---

# Step 8 — Scan Results Summary

From page 6 :

Semgrep scanned:

* **1015 files**
* Using **1062 rules**
* Across multiple languages:

  * JavaScript
  * TypeScript
  * JSON
  * HTML
  * YAML
  * Dockerfile
  * Bash

---

# Timeout Warnings

Semgrep produced timeout warnings on large frontend libraries such as:

```
frontend/src/assets/private/three.js
```

This is expected for large JavaScript files.

(Shown on page 6 )

---

# Findings Summary — 41 Code Findings

Semgrep detected:

```
41 security issues
```

(Referenced on page 6 )

---

# Example Finding — SQL Injection (Sequelize)

From page 7 :

Affected files:

```
data/static/codefixes/dbSchemaChallenge_1.ts
data/static/codefixes/dbSchemaChallenge_3.ts
```

Flagged code:

```typescript
models.sequelize.query("SELECT * FROM Products WHERE ((name LIKE '%"+criteria+"%' ...
```

---

## Why This Is Vulnerable

User-controlled input `criteria` is directly concatenated into SQL query:

```sql
SELECT * FROM Products WHERE name LIKE '%<user_input>%'
```

This allows injection payloads such as:

```
' OR 1=1 --
```

Which could result in:

```sql
SELECT * FROM Products WHERE name LIKE '%' OR 1=1 -- %'
```

Leading to:

* Data leakage
* Full table disclosure
* Possible database compromise

---

# Secure Alternative (Parameterized Query)

```typescript
models.sequelize.query(
  "SELECT * FROM Products WHERE name LIKE :criteria",
  {
    replacements: { criteria: `%${criteria}%` },
    type: QueryTypes.SELECT
  }
)
```

---

# Security Value Added to CI/CD

By integrating Semgrep into CI:

* Every push is automatically scanned
* Developers get immediate feedback
* Vulnerabilities detected early
* No manual security scan required
* Security becomes part of DevOps workflow

---

# Skills Demonstrated

* GitHub Actions workflow creation
* YAML configuration
* CI/CD pipeline security integration
* SAST tooling (Semgrep)
* Static analysis interpretation
* SQL injection analysis
* Secure coding remediation

---

# Security Impact

This exercise demonstrates:

* Shift-left security implementation
* Automation of code security scanning
* Detection of real injection flaws
* DevSecOps integration in modern pipelines

Tell me how you'd like to structure your final portfolio.

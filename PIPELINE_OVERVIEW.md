# Repository Automation & CI/CD Workflows

This document outlines the automated workflows configured in `.github/workflows/` to handle testing, security scans, and releases. 

## Overview

| Workflow Name | File | Trigger | Purpose |
| :--- | :--- | :--- | :--- |
| **Hello CI** | `hello-ci.yml` | Push / PR to `main` | Prints 'Hello from CI' into the workflow log. |
| **Python Tests** | `python-tests.yml` | Push / PR to `main` or Push to `week-4-artifact` | Runs pytest and generates build report artifact. |
| **Security Scan** | `security-scan.yml` | Push / PR to `main` or Push to `week-5-security` | Runs bandit security scan. |
| **Release** | `release.yml` | Tag push (`v*.*.*`) | Runs pytest, bandit, and generates a build report artifact. |

---

## Workflow Details

### 1. Hello CI (`hello-ci.yml`)
Prints 'Hello from CI' into the workflow log.
* **Triggers:** `push` and `pull_request` targeting `main`.
* **Jobs:**
  1. `hello`: Prints 'Hello from CI' to workflow logs.
* **Required Secrets:** None.

### 2. Python Tests (`python-tests.yml`)
Automatically updates the staging environment whenever new features are merged into `develop`.
* **Triggers:** `push` and `pull_request` targeting `main` or `push` targeting `week-4-artifact`.
* **Jobs:**
  1. `test-and-build`: Runs tests on python code and ensures python code works. Creates and upload a report file as a workflow artifact. 
* **Required Secrets:** None.

### 3. Security Scan (`security-scan.yml`)
Automatically updates the staging environment whenever new features are merged into `develop`.
* **Triggers:** `push` and `pull_request` targeting `main` or `push` targeting `week-5-security`.
* **Jobs:**
  1. `bandit-scan`: Bandit is installed and runs security tests, recursively scanning the security_examples folder. 
* **Required Secrets:** None.

### 4. Release (`release.yml`)
Automatically updates the staging environment whenever new features are merged into `develop`.
* **Triggers:** tag `push` containing `v*.*.*`.
* **Jobs:**
  1. `release-build`: Runs tests on python code and ensures python code works. Bandit is installed and runs security tests, recursively scanning the security_examples folder. Creates and upload a report file as a workflow artifact. 
* **Required Secrets:** None.

---

## How This Workflow Supports CI/CD
This pipeline supports CI/CD by enabling fast and reliable automated testing. This help developers build quality into the software product. Automated testing creates a fast feedback loop. It also helps developers catch issues early and fix them before they become bigger issues. When the tests are passed then the developer will be confident that the code will run successfully after deployment. 

---

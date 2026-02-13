# GitHub Actions Lab

This repository contains two GitHub Actions workflows created to demonstrate automated CI pipelines, job dependencies, and multi‑platform testing.

---

## ## Workflow 1: Dependent Jobs

This workflow shows how to run jobs in a specific order using the `needs` keyword.

### **Job Order**
1. **build** – Simulates building the application  
2. **test** – Runs only after build completes  
3. **deploy** – Runs after test finishes  

### **Key Concepts**
- `needs` → controls job dependencies  
- `runs-on` → sets VM image (`ubuntu-latest`)  
- Jobs run in a strict sequence (build → test → deploy)

---

## ## Workflow 2: Multi‑Platform Testing

This workflow demonstrates running jobs in **parallel** across different operating systems.

### **Operating Systems**
- **Ubuntu (ubuntu-latest)**
- **Windows (windows-latest)**
- **macOS (macos-latest)**

### **Each Job Performs**
- Checks out repository code  
- Prints OS information  
- Runs an OS‑specific command  
- Creates a file and outputs its contents  

Jobs do **not** use `needs`, so they execute **simultaneously**.

---

## ## Challenges & Solutions

During the project, I encountered issues with pulling and merging changes between branches. Pulling updates from `main` caused merge conflicts because different changes were made to the same files. GitHub blocked the merge until the conflicts were resolved. To fix this, I reviewed both versions of each conflicting file, selected the correct content manually, and committed the resolved version. After cleaning up the conflicts, the merge completed successfully. This helped me better understand how Git handles conflicting edits and how to manage branches more carefully.

---

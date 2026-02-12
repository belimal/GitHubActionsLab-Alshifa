# GitHub Actions Lab

## Workflow 1 — Dependent Jobs
This workflow demonstrates **job dependencies** using the `needs` keyword.  
Jobs run in this order:
1. build
2. test (needs: build)
3. deploy (needs: test)

Key concepts:
- `needs` controls job order
- `runs-on` specifies the VM image (ubuntu-latest)

---

## Workflow 2 — Multi-Platform Testing
This workflow runs **three jobs in parallel** on:
- Ubuntu
- Windows
- macOS

Key concepts:
- Parallel jobs = no `needs`
- OS-specific behavior using `runs-on`
- Each job prints OS information and creates a file

---

## Challenges & Solutions
During this lab, one of the main challenges I encountered was dealing with merge and pull issues while working with Git and GitHub. When switching branches and creating pull requests, I experienced merge conflicts because multiple changes affected the same files. This prevented the branch from merging cleanly into the main branch. To resolve the issue, I carefully reviewed the conflicting sections, selected the correct version of the code, manually fixed the differences, and completed the merge. Successfully resolving these conflicts helped me better understand how Git handles collaborative updates and how to maintain clean version history.

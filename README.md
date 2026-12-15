# Elevate Lab - Fourth Task: Version-Controlled DevOps Project

## Objective
Manage a DevOps project using Git best practices with Git and GitHub.

## Branching Strategy
- `main` — Production-ready, protected branch
- `dev` — Integration branch for features
- `feature/*` — Individual feature work

## Workflow
1. Create `feature/*` branch from `dev`
2. Commit changes with conventional messages
3. Open PR → merge into `dev`
4. Open PR → merge `dev` into `main`
5. Tag releases on `main`

## Version Tags
- `v1.0.0` — Initial setup with `.gitignore` and branching model

## .gitignore
Excludes OS files, IDE configs, logs, and Python virtual environments.

## Repository
https://github.com/Thulasi30-k/Elevate_lab_fourth_task

## Task Checklist
- [x] Initialized repository and pushed to GitHub
- [x] Created dev, feature, and main branches
- [x] Added .gitignore and v1.0.0 tag
- [x] Merged feature branch via Pull Request
- [x] Merged dev branch into main via Pull Request

## Merge Confirmation
- PR #1: feature/add-gitignore → main (merged)
- PR #2: dev → main (merged as 55be7b2)

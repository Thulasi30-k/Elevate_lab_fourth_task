# Version-Controlled DevOps Project
Manage a DevOps project using Git best practices with Git and GitHub.
## Branching Strategy
- main — Production-ready, protected branch
- dev — Integration branch for features
- feature/* — Individual feature work
## Workflow
1. Create feature/* branch from dev
2. Commit changes with conventional messages
3. Open PR → merge into dev
4. Open PR → merge dev into main
5. Tag releases on main
## Version Tags
- v1.0.0 — Initial setup with .gitignore and branching model
## .gitignore
Excludes OS files, IDE configs, logs, and Python virtual environments.
## Task Checklist
Initialized repository and pushed to GitHub
Created dev, feature, and main branches
Added .gitignore and v1.0.0 tag
Merged feature branch via Pull Request
Merged dev branch into main via Pull Request
## Merge Confirmation
- PR #1: feature/add-gitignore → main (merged)
- PR #2: dev → main 

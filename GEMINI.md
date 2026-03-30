# Repository Synchronization Instructions

## Remote Repository
- URL: `https://github.com/cpukwon/ksw_1.git`

## Synchronization Workflow

### Pull from Remote
To update the local workspace with the latest changes from the remote:
```bash
git pull origin main
```

### Push to Remote
To save your local changes to the remote:
1. Stage your changes: `git add .`
2. Commit your changes: `git commit -m "Update from local"`
3. Push to the remote: `git push origin main`

## Guidelines
- Always pull before starting new changes to avoid conflicts.
- Commit regularly with meaningful messages.
- Ensure `GEMINI.md` is updated if the repository structure or synchronization workflow changes.

# Publish to GitHub

## 1. Initialize git repository
```bash
cd /Users/bannatti/Desktop/codex\ projects/github/skyhigh-airlines-management-system
git init
```

## 2. Add files and first commit
```bash
git add .
git commit -m "Initial commit: documented Sky High Airlines OOP project"
```

## 3. Create an empty GitHub repository
Create a new repo on GitHub (for example: `skyhigh-airlines-management-system`) without adding README or license (already present locally).

## 4. Connect local repo to GitHub remote
```bash
git branch -M main
git remote add origin https://github.com/<your-username>/skyhigh-airlines-management-system.git
git push -u origin main
```

## 5. Verify upload
- Confirm `README.md` renders properly on GitHub.
- Confirm `docs/` and `src/main.cpp` are visible.
- Add repo topics (`cpp`, `oop`, `airline-management-system`) for discoverability.

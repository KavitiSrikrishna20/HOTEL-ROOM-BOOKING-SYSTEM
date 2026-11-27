# Hotel Room Booking System

## Branch workflow

- `main` contains the final, tested project code.
- `develop` is the integration branch for development.
- Each `feature/*` branch is created from `develop`.

Create a feature branch from the latest `develop`:

```powershell
git switch develop
git pull origin develop
git switch -c feature/your-feature
```

Commit and push feature work:

```powershell
git add .
git commit -m "Describe the feature"
git push -u origin feature/your-feature
```

After the feature is complete and tested, merge it into `develop`:

```powershell
git switch develop
git pull origin develop
git merge --no-ff feature/your-feature
git push origin develop
```

Only after `develop` is complete and tested, promote it to `main`:

```powershell
git switch main
git pull origin main
git merge --no-ff develop
git push origin main
```

Resolve and test any merge conflicts before committing or pushing the merge.

# testing-repo — Test Fixture

This is a **bare Git repository fixture** used by the qits integration tests to exercise repository operations (clone, pull, branch discovery, etc.) against a real Git remote.

## Why this exists

Integration tests need a stable, reproducible Git remote that can be cloned without network dependencies. This repository provides exactly that — a tiny repo with known commits and branches that lives inside the project.

## Structure

```
origin  →  ../testing-repo.git   (the bare repo tracked by the parent project)
```

This working copy is a **Git submodule** so you can inspect and modify the fixture easily. Changes you push here update the bare repo used by tests.

## Branches

| Branch  | Commits | Files       | Purpose                          |
|---------|---------|-------------|----------------------------------|
| `master`  | 3       | `hello.txt` | Default branch, simple history   |
| `feature` | 3       | `hello.txt`, `feature.txt` | Branch with divergent history |

## Commits

```
140998c Add feature.txt
6e7efaa Add hello.txt
356d0fa Initial commit
```

## Modifying the fixture

```bash
# Create a new branch for a test scenario
git checkout -b new-scenario
# ... add files / commits ...

# Push back to the bare repo (updates the fixture)
git push origin new-scenario
```

After pushing, the parent project will see the updated bare repo. Commit the submodule pointer change in the parent repo:

```bash
cd ../../../../../..
git add service/src/test/resources/fixtures/testing-repo
git commit -m "Update test fixture with new-scenario branch"
```

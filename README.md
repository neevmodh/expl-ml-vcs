# MLOps — Task 1: Version Control with Git and DVC

This practical demonstrates how to manage source code and datasets separately in a machine learning project using Git, DVC (Data Version Control), and GitHub.

**Project:** `expl-ml-vcs`  
**Environment:** macOS (zsh)  
**Repository:** [neevmodh/expl-ml-vcs](https://github.com/neevmodh/expl-ml-vcs)  
**Status:** Task 1 completed

## Objectives

- [x] **Goal 1:** Initialize Git and DVC in `expl-ml-vcs`.
- [x] **Goal 2:** Exclude CSV files, ML models, and `.venv` using `.gitignore`.
- [x] **Goal 3:** Verify clean tracking with `git status`.
- [x] Track a sample dataset with DVC and compare hashes.
- [x] Push the Git repository to GitHub and verify matching commit SHA values.

## Step 1 — Create and initialize the project

```bash
mkdir expl-ml-vcs
cd expl-ml-vcs
git init
brew install dvc
dvc init
```

- `mkdir` creates a directory; `cd` enters it.
- `git init` creates the local Git repository (`.git/`).
- `brew install dvc` installs DVC on macOS using Homebrew.
- `dvc init` initializes DVC configuration and metadata.

The initial `pip install dvc` attempt returned `zsh: command not found: pip`. Homebrew was used instead. Some dependency-linking conflicts were reported, but the subsequent DVC commands worked.

```bash
git --version
dvc --version
ls -la
```

`ls -la` lists all files, including hidden files, in long format.

## Step 2 — Configure `.gitignore`

```bash
touch .gitignore
nano .gitignore
```

Add the following rules:

```gitignore
# CSV files
*.csv

# Model files
models/
*.pkl
*.joblib
*.h5
*.pt
*.pth

# Virtual environment
.venv/
```

The `*` wildcard matches filename characters. A trailing `/` matches directories. These rules keep datasets, model artifacts, and local Python environments out of Git.

```bash
cat .gitignore
```

## Step 3 — Test Git tracking and commit

```bash
mkdir -p models .venv
touch dataset.csv models/model.pkl .venv/test.txt train.py
git status
git add .
git commit -m "step2"
git status
```

`-p` creates parent directories if needed; `touch` creates empty test files. `git add .` stages eligible files and `git commit -m` records a local snapshot with a message. The model and training files are placeholders, not a trained ML model or a real training script.

**Observed result:**

```text
On branch main
nothing to commit, working tree clean
```

Additional checks:

```bash
git ls-files
git status --short --ignored
git check-ignore -v dataset.csv models/model.pkl .venv/test.txt
```

These list tracked files, display ignored files, and identify the matching ignore rules, respectively.

## Step 4 — Track data using DVC and verify hashes

```bash
git rev-parse HEAD
git hash-object dataset.csv
git rev-parse --show-object-format
dvc add dataset.csv
cat dataset.csv.dvc
md5 -q dataset.csv
```

| Command | Purpose |
|---|---|
| `git rev-parse HEAD` | Display the current Git commit SHA |
| `git hash-object dataset.csv` | Calculate the Git file object hash without staging it |
| `git rev-parse --show-object-format` | Display the repository hash algorithm |
| `dvc add dataset.csv` | Store the dataset in the DVC cache and create metadata |
| `cat dataset.csv.dvc` | Display DVC metadata |
| `md5 -q dataset.csv` | Calculate the raw file MD5 on macOS |

**Observed metadata for the initial empty dataset:**

```yaml
outs:
- md5: d41d8cd98f00b204e9800998ecf8427e
  size: 0
  hash: md5
  path: dataset.csv
```

The Git repository uses SHA-1, while DVC uses MD5 for this local file. The Git object hash includes an object header, so it is not the same as a raw file checksum.

## Step 5 — Modify the dataset and detect changes

Run once on the initially empty CSV:

```bash
echo "name,marks" >> dataset.csv
echo "Neev,95" >> dataset.csv
git hash-object dataset.csv
dvc status
```

`>>` appends text to the file. DVC detects that the dataset differs from its recorded version:

```text
dataset.csv.dvc:
    changed outs:
        modified: dataset.csv
```

Update the tracked data version and commit its metadata:

```bash
dvc add dataset.csv
cat dataset.csv.dvc
git add dataset.csv.dvc
git commit -m "Track dataset using DVC"
git status
dvc status
```

**Observed updated metadata:**

```yaml
outs:
- md5: d5d1255239bc8e93eedf7ac57328b318
  size: 19
  hash: md5
  path: dataset.csv
```

| Dataset state | Git SHA-1 object hash | DVC MD5 |
|---|---|---|
| Empty (0 bytes) | `e69de29bb2d1d6434b8b29ae775ad8c2e48c5391` | `d41d8cd98f00b204e9800998ecf8427e` |
| Updated (19 bytes) | `c6a49dd242fd7e519083c9bc89a7b596319c986d` | `d5d1255239bc8e93eedf7ac57328b318` |

Both hashes changed when the dataset changed. Only the updated `.dvc` metadata was committed to Git in this practical; the CSV itself remained ignored.

## Step 6 — Configure GitHub and push

The following commands document the initial setup. The GitHub repository already exists, so repository creation and remote setup do not need to be repeated for future pushes.

```bash
git config user.name "neevmodh"
git config --global user.email "YOUR_GITHUB_EMAIL"
gh auth login
gh auth status
git branch -M main
gh repo create expl-ml-vcs --public
git remote add origin https://github.com/neevmodh/expl-ml-vcs.git
git remote -v
git push -u origin main
```

Replace `YOUR_GITHUB_EMAIL` with a verified GitHub email if reproducing the setup. GitHub CLI (`gh`) must be installed; on macOS use `brew install gh` if needed.

- `--global` sets the default configuration for the current user.
- `-M` force-renames the current branch to `main`.
- `--public` makes the GitHub repository public.
- `origin` is the conventional remote name.
- `-u` sets the upstream tracking branch for future pushes.

The initial push failed because no remote destination had been configured. Adding `origin` and running `git push -u origin main` resolved the issue.

## Step 7 — Verify local and remote synchronization

```bash
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

**Observed commit SHA at the end of Task 1 (before adding this README):**

| Location | Commit SHA |
|---|---|
| Local Git | `7dfc8bda15467cebe73468321e93c8cab5a95716` |
| GitHub `main` | `7dfc8bda15467cebe73468321e93c8cab5a95716` |

The identical commit SHA values confirmed a successful push. A later README commit will produce a new SHA.

## Git and DVC in MLOps

| Feature | Git | DVC |
|---|---|---|
| Primary role | Source code and configuration versioning | Dataset and model versioning |
| Hash in this practical | SHA-1 | MD5 |
| Local storage | `.git/` | `.dvc/cache/` (default) |
| Remote storage | GitHub | Configured filesystem or cloud storage |
| Upload | `git push` | `dvc push` |
| Download | `git pull` | `dvc pull` |

### Project structure

```text
expl-ml-vcs/
├── .git/             # Local Git history
├── .dvc/             # DVC configuration and local cache
├── .dvcignore        # DVC exclusion rules
├── .gitignore        # Git exclusion rules
├── dataset.csv       # DVC-managed dataset; ignored by Git
├── dataset.csv.dvc   # Dataset metadata tracked by Git
├── models/           # Ignored model placeholders
├── .venv/            # Ignored test environment directory
├── train.py          # Training code placeholder
└── README.md         # Task 1 documentation
```

### DVC storage

```bash
dvc cache dir
dvc remote list
dvc status
```

The actual dataset is held in the local DVC cache. No DVC remote was configured in Task 1. GitHub contains the code and DVC metadata, not the CSV contents. A separate DVC remote and `dvc push` would be necessary to share or back up the dataset remotely.

## Result and conclusion

```text
Git: nothing to commit, working tree clean
DVC: Data and pipelines are up to date.
```

All three original goals were achieved. Git and DVC were initialized, unwanted files were excluded, and clean tracking was verified. The additional dataset hashing demonstration and matching local/GitHub commit SHA values illustrate the foundation for reproducible MLOps workflows.

## Official documentation

- [Git init](https://git-scm.com/docs/git-init)
- [Git ignore rules](https://git-scm.com/docs/gitignore)
- [Git status](https://git-scm.com/docs/git-status)
- [DVC init](https://dvc.org/doc/command-reference/init)
- [DVC add](https://dvc.org/doc/command-reference/add)
- [GitHub CLI](https://cli.github.com/manual/)

# Git, GitHub & GitLab — Version Control

> Dokumentasi lengkap Git, GitHub, dan GitLab: dari dasar sampai advanced workflows.

## Daftar Isi

- [Git — Version Control System](#git--version-control-system)
- [Git Dasar](#git-dasar)
- [Branching & Merging](#branching--merging)
- [Remote Repository](#remote-repository)
- [Advanced Git](#advanced-git)
- [GitHub](#github)
  - [Fitur GitHub](#fitur-github)
  - [GitHub Actions](#github-actions)
  - [GitHub CLI](#github-cli)
- [GitLab](#gitlab)
  - [Fitur GitLab](#fitur-gitlab)
  - [GitLab CI/CD](#gitlab-cicd)
- [Perbandingan GitHub vs GitLab](#perbandingan-github-vs-gitlab)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Git — Version Control System

**Git** adalah **distributed version control system (DVCS)** yang melacak perubahan file dari waktu ke waktu. Dibuat oleh Linus Torvalds (pembuat Linux) di 2005.

```
┌──────────────────────────────────────────────────────────────┐
│                    GIT WORKFLOW                              │
│                                                               │
│  Working Directory  →  Staging Area  →  Local Repository     │
│  (edit files)          (git add)         (git commit)         │
│                                                               │
│  Local Repository  →  Remote Repository                      │
│  (git push)           (GitHub/GitLab)                        │
│                                                               │
│  Remote Repository  →  Local Repository                      │
│  (git clone/pull)     (update local)                         │
└──────────────────────────────────────────────────────────────┘
```

### Instalasi & Konfigurasi

```bash
# Install
# Ubuntu/Debian
sudo apt install git

# macOS
brew install git

# Windows: https://git-scm.com/download/win

# Verify
git --version

# ── KONFIGURASI (wajib, sekali saja) ──
git config --global user.name "Nama Kamu"
git config --global user.email "email@example.com"

# Default branch name
git config --global init.defaultBranch main

# Default editor
git config --global core.editor "code --wait"  # VS Code
git config --global core.editor "vim"          # Vim

# Line ending (Windows)
git config --global core.autocrlf true
# Line ending (macOS/Linux)
git config --global core.autocrlf input

# Alias berguna
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.last "log -1 HEAD"
git config --global alias.unstage "reset HEAD --"
git config --global alias.amend "commit --amend --no-edit"

# Lihat config
git config --list
git config user.name
```

---

## Git Dasar

```bash
# ── INIT REPOSITORY ──
git init                          # Init di folder existing
git init my-project               # Init folder baru

# ── CLONE ──
git clone https://github.com/user/repo.git
git clone https://github.com/user/repo.git my-folder  # Custom folder
git clone git@github.com:user/repo.git                 # SSH

# ── STATUS & LOG ──
git status                        # Cek status
git status -s                     # Short format
git log                           # Commit history
git log --oneline                 # Compact
git log --oneline --graph --all   # Visual branch graph
git log --author="John"           # Filter author
git log --since="2024-01-01"      # Filter date
git log -p -2                     # Last 2 commits with diff
git log --stat                    # Commit stats
git reflog                        # Semua referensi (termasuk yang di-reset)

# ── STAGING & COMMIT ──
git add file.txt                  # Stage specific file
git add src/                      # Stage folder
git add .                         # Stage semua perubahan
git add -p                        # Stage per chunk (interactive)
git add -u                        # Stage modified/deleted (tanpa untracked)

git commit -m "feat: add login page"
git commit -m "fix: resolve auth bug" -m "Closes #123"
git commit -am "fix: quick fix"    # Add + commit (hanya tracked files)
git commit --amend -m "new msg"   # Edit last commit message
git commit --amend --no-edit      # Amend tanpa ubah message

# ── DIFF ──
git diff                          # Unstaged changes
git diff --staged                 # Staged changes
git diff HEAD                     # Semua changes (staged + unstaged)
git diff main..feature            # Perbandingan branch
git diff commit1 commit2         # Perbandingan commit

# ── UNDO / REVERT ──
git restore file.txt              # Discard unstaged changes
git restore --staged file.txt     # Unstage file
git restore --staged .            # Unstage semua
git checkout -- file.txt          # Discard changes (old syntax)

git reset HEAD~1                  # Soft reset (keep changes staged)
git reset --soft HEAD~1           # Soft reset (keep changes staged)
git reset --hard HEAD~1           # Hard reset (hapus changes total)
git reset --hard origin/main      # Reset ke remote state

git revert <commit-hash>           # Buat commit baru yang membalikkan
git revert HEAD                   # Revert last commit

# ── STASH ──
git stash                         # Simpan changes sementara
git stash save "work in progress" # Stash dengan nama
git stash list                    # List stash
git stash pop                     # Ambil stash terhapus
git stash apply                   # Ambil stash (tetap di list)
git stash apply stash@{2}         # Ambil stash specific
git stash drop                    # Hapus stash teratas
git stash clear                   # Hapus semua stash

# ── .gitignore ──
# Buat file .gitignore di root project
```
```gitignore
# Dependencies
node_modules/
vendor/
.venv/

# Build output
dist/
build/
.next/
out/

# Environment
.env
.env.local
.env.*.local

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Testing
coverage/
.nyc_output/

# Misc
*.tgz
.cache/
.temp/
```

```bash
# ── TAG ──
git tag v1.0.0                    # Lightweight tag
git tag -a v1.0.0 -m "Release 1.0.0"  # Annotated tag
git tag                           # List tags
git tag -l "v1.*"                 # Filter tags
git push origin v1.0.0            # Push specific tag
git push origin --tags            # Push semua tags
git tag -d v1.0.0                 # Delete local tag
git push origin --delete v1.0.0   # Delete remote tag
```

---

## Branching & Merging

```bash
# ── BRANCH ──
git branch                        # List local branches
git branch -a                     # List semua branches (termasuk remote)
git branch -v                     # Branch + last commit
git branch feature/login          # Buat branch
git checkout -b feature/login     # Buat + switch (old syntax)
git switch -c feature/login       # Buat + switch (new syntax, recommended)
git switch main                   # Switch branch

# Rename branch
git branch -m old-name new-name   # Rename current branch
git branch -m new-name            # Rename current branch (short)

# Delete branch
git branch -d feature/login       # Delete (kalau sudah merged)
git branch -D feature/login       # Force delete (belum merged)
git push origin --delete feature/login  # Delete remote branch

# ── MERGING ──
git switch main
git merge feature/login           # Merge feature ke main
git merge --no-ff feature/login   # Always buat merge commit
git merge --squash feature/login  # Squash semua commits jadi satu

# Abort merge (kalau conflict)
git merge --abort

# ── REBASE ──
git switch feature/login
git rebase main                   # Rebase feature onto main

# Interactive rebase (edit/squash/drop commits)
git rebase -i HEAD~5              # Edit 5 commits terakhir
# Di editor:
# pick   = pakai commit
# reword = ubah message
# edit   = edit commit
# squash = gabung dengan sebelumnya (keep message)
# fixup  = gabung dengan sebelumnya (drop message)
# drop   = hapus commit

# Abort rebase
git rebase --abort

# Continue setelah resolve conflict
git rebase --continue

# ── CHERRY-PICK ──
git cherry-pick <commit-hash>     # Ambil commit specific
git cherry-pick --no-commit <hash>  # Cherry-pick tanpa auto-commit
git cherry-pick -n <hash>         # Sama (--no-commit)

# ── CONFLICT RESOLUTION ──
# Saat merge/rebase conflict:
# 1. Edit file yang conflict
# 2. Hapus conflict markers (<<<<<<<, =======, >>>>>>>)
# 3. git add <file>
# 4. git commit (merge) atau git rebase --continue (rebase)
```

---

## Remote Repository

```bash
# ── REMOTE ──
git remote -v                     # List remotes
git remote add origin https://github.com/user/repo.git
git remote add upstream https://github.com/original/repo.git
git remote rename origin old-origin
git remote remove origin

# ── PUSH ──
git push origin main              # Push ke remote
git push -u origin main           # Push + set upstream (tracking)
git push --force                  # Force push (HATI-HATI!)
git push --force-with-lease       # Force push yang lebih aman
git push origin --all             # Push semua branches
git push origin --tags            # Push semua tags

# ── PULL & FETCH ──
git fetch origin                  # Download changes tanpa merge
git fetch --all                   # Fetch semua remotes
git pull origin main              # Fetch + merge
git pull --rebase origin main     # Fetch + rebase (cleaner history)

# ── TRACKING ──
git branch -vv                    # Lihat tracking branches
git branch --set-upstream-to=origin/main main  # Set tracking

# ── FORK WORKFLOW ──
# 1. Fork repo di GitHub/GitLab
git clone https://github.com/YOUR-USER/repo.git
git remote add upstream https://github.com/ORIGINAL-USER/repo.git

# 2. Sync fork dengan upstream
git fetch upstream
git switch main
git merge upstream/main

# 3. Buat feature branch, push, buat PR/MR
git switch -c feature/my-feature
# ... work ...
git push origin feature/my-feature
# Buat Pull Request / Merge Request
```

---

## Advanced Git

```bash
# ── BISECT (cari commit yang bikin bug) ──
git bisect start
git bisect bad                    # Current commit = bad
git bisect good v1.0.0            # v1.0.0 = good
# Git checkout commit di tengah, test, lalu:
git bisect good                   # Kalau commit ini good
git bisect bad                    # Kalau commit ini bad
# Ulangi sampai ketemu commit penyebab
git bisect reset

# ── BLAME (siapa edit line ini?) ──
git blame file.txt
git blame -L 10,20 file.txt      # Line 10-20 saja
git blame --since="2 weeks ago" file.txt

# ── BISECT (cari commit yang bikin bug) ──
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
# Git otomatis checkout commit di tengah
# Test, lalu:
git bisect good  # atau git bisect bad
# Ulangi sampai ketemu
git bisect reset

# ── WORKTREE (multiple working directories) ──
git worktree add ../hotfix hotfix/urgent
# Sekarang punya 2 working directory dari 1 repo
git worktree list
git worktree remove ../hotfix

# ── SUBMODULE ──
git submodule add https://github.com/user/lib.git libs/git
git submodule update --init --recursive
# Clone dengan submodules
git clone --recurse-submodules https://github.com/user/repo.git

# ── HOOKS ──
# .git/hooks/pre-commit
#!/bin/sh
npm run lint
npm test
# Kalau exit code != 0, commit dibatalkan

# Skip hook
git commit --no-verify

# ── COMMIT CONVENTION (Conventional Commits) ──
# Format: <type>(<scope>): <description>
#
# Types:
#   feat:     New feature
#   fix:      Bug fix
#   docs:     Documentation
#   style:    Formatting (no logic change)
#   refactor: Code change (no bug fix, no feature)
#   perf:     Performance improvement
#   test:     Adding/fixing tests
#   chore:    Build, CI, tooling
#   ci:       CI/CD changes
#   revert:   Revert commit
#
# Examples:
git commit -m "feat(auth): add OAuth2 login with GitHub"
git commit -m "fix(api): resolve 500 error on user endpoint"
git commit -m "docs(readme): update installation guide"
git commit -m "refactor(posts): extract validation logic"
git commit -m "perf(query): add index for user lookup"
git commit -m "chore(deps): update Next.js to 15.0"
git commit -m "feat!: breaking change in API response format"
# ! setelah type = breaking change
```

---

## GitHub

### Fitur GitHub

```
┌──────────────────────────────────────────────────────────────┐
│                     GITHUB FEATURES                           │
│                                                               │
│  ✅ Repositories (public & private)                          │
│  ✅ Pull Requests (code review, discussions)                 │
│  ✅ Issues (bug tracking, feature requests)                  │
│  ✅ Actions (CI/CD)                                          │
│  ✅ Packages (npm, Docker, Maven registry)                   │
│  ✅ Pages (static site hosting)                              │
│  ✅ Wikis                                                     │
│  ✅ Projects (kanban board)                                  │
│  ✅ Discussions (forum-like Q&A)                             │
│  ✅ Codespaces (cloud IDE)                                   │
│  ✅ Copilot (AI code assistant)                              │
│  ✅ Security (Dependabot, code scanning, secret scanning)    │
│  ✅ Releases (versioned releases with changelog)             │
│  ✅ Branch protection rules                                  │
│  ✅ CODEOWNERS (auto review assignment)                      │
└──────────────────────────────────────────────────────────────┘
```

### GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

# Cancel previous runs untuk branch yang sama
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npm run type-check

      - name: Test
        run: npm test -- --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run build

  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          vercel-args: '--prod'
```

```yaml
# .github/workflows/pr-check.yml
name: PR Checks

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm test

      - name: Check PR title format
        uses: amannn/action-semantic-pull-request@v5
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### GitHub CLI

```bash
# Install
# macOS: brew install gh
# Ubuntu: sudo apt install gh
# Windows: winget install --id GitHub.cli

# Auth
gh auth login

# ── REPOS ──
gh repo create my-project --public --description "My project"
gh repo clone user/repo
gh repo fork user/repo
gh repo view --web

# ── ISSUES ──
gh issue create --title "Bug: login fails" --body "Description..." --label "bug"
gh issue list --state open --author @me --label "bug"
gh issue view 123
gh issue close 123
gh issue reopen 123

# ── PULL REQUESTS ──
gh pr create --title "feat: add login" --body "Closes #123" --reviewer colleague
gh pr list --state open
gh pr view 456
gh pr checkout 456
gh pr merge 456 --squash --delete-branch
gh pr review 456 --approve
gh pr review 456 --request-changes --body "Please fix lint errors"

# ── ACTIONS ──
gh run list
gh run view <run-id>
gh run rerun <run-id>
gh run watch <run-id>  # Real-time

# ── SECRETS ──
gh secret set MY_SECRET
gh secret list
gh secret remove MY_SECRET

# ── ALIASES ──
gh alias set prc "pr create --web"
gh alias set prv "pr view --web"
```

---

## GitLab

### Fitur GitLab

```
┌──────────────────────────────────────────────────────────────┐
│                     GITLAB FEATURES                           │
│                                                               │
│  ✅ Semua fitur GitHub +                                     │
│  ✅ Built-in CI/CD (lebih powerful dari Actions)            │
│  ✅ Built-in Container Registry                              │
│  ✅ Built-in Kubernetes integration                          │
│  ✅ Self-hosting (Community & Enterprise Edition)            │
│  ✅ Built-in monitoring & alerting                           │
│  ✅ Built-in security scanning (SAST/DAST/DAST)             │
│  ✅ Built-in package management                              │
│  ✅ Epics & Roadmaps (project management)                    │
│  ✅ Milestones & burndown charts                             │
│  ✅ Wiki & static site hosting (Pages)                       │
│  ✅ Free private repos (unlimited)                           │
│  ✅ Free CI/CD minutes (400 min/mo on SaaS)                  │
└──────────────────────────────────────────────────────────────┘
```

### GitLab CI/CD

```yaml
# .gitlab-ci.yml
stages:
  - lint
  - test
  - build
  - deploy

variables:
  NODE_VERSION: "20"
  DOCKER_IMAGE: node:20-alpine

# Cache dependencies
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - .npm/

# Reusable config
.default_config: &default_config
  image: ${DOCKER_IMAGE}
  before_script:
    - npm ci --cache .npm --prefer-offline

# ── LINT STAGE ──
lint:
  <<: *default_config
  stage: lint
  script:
    - npm run lint
    - npm run type-check
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "main"

# ── TEST STAGE ──
unit-test:
  <<: *default_config
  stage: test
  script:
    - npm test -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.?\d*)%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
    paths:
      - coverage/
    expire_in: 1 week

integration-test:
  <<: *default_config
  stage: test
  services:
    - postgres:16-alpine
  variables:
    POSTGRES_DB: test
    POSTGRES_USER: test
    POSTGRES_PASSWORD: test
    DATABASE_URL: postgresql://test:test@postgres:5432/test
  script:
    - npx prisma migrate deploy
    - npm run test:integration

# ── BUILD STAGE ──
build:
  <<: *default_config
  stage: build
  script:
    - npm run build
  artifacts:
    paths:
      - .next/
      - dist/
    expire_in: 1 hour
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

build-docker:
  stage: build
  image: docker:24-dind
  services:
    - docker:24-dind
  variables:
    DOCKER_IMAGE: ${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA}
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t ${DOCKER_IMAGE} .
    - docker push ${DOCKER_IMAGE}
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

# ── DEPLOY STAGE ──
deploy-staging:
  stage: deploy
  image: alpine/k8s:1.28.2
  script:
    - kubectl config use-context staging
    - kubectl set image deployment/app app=${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA}
    - kubectl rollout status deployment/app
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

deploy-production:
  stage: deploy
  image: alpine/k8s:1.28.2
  script:
    - kubectl config use-context production
    - kubectl set image deployment/app app=${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA}
    - kubectl rollout status deployment/app
  environment:
    name: production
    url: https://www.example.com
  when: manual  # Butuh manual approval
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

```yaml
# .gitlab-ci.yml — Advanced dengan includes & templates
include:
  - template: Security/SAST.gitlab-ci.yml
  - template: Security/Dependency-Scanning.gitlab-ci.yml
  - template: Security/Secret-Detection.gitlab-ci.yml

stages:
  - .pre
  - lint
  - test
  - build
  - deploy
  - .post

# Reusable job template
.node-job:
  image: node:20-alpine
  before_script:
    - npm ci --cache .npm --prefer-offline
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - node_modules/
      - .npm/

lint:
  extends: .node-job
  stage: lint
  script:
    - npm run lint

test:
  extends: .node-job
  stage: test
  script:
    - npm test -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.?\d*)%/'

# Merge request specific jobs
mr-pipeline:
  stage: test
  script:
    - npm run test:mr
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

# Scheduled pipeline (cron)
nightly-test:
  stage: test
  script:
    - npm run test:full
  rules:
    - if: $CI_PIPELINE_SOURCE == "schedule"
```

---

## Perbandingan GitHub vs GitLab

| Aspek | GitHub | GitLab |
|---|---|---|
| **CI/CD** | GitHub Actions (marketplace) | GitLab CI/CD (built-in, lebih powerful) |
| **Self-host** | GitHub Enterprise ($$$) | GitLab CE (free) / EE |
| **Container Registry** | GitHub Packages | Built-in (free) |
| **Kubernetes** | Manual integration | Built-in integration |
| **Security scanning** | CodeQL, Dependabot (free) | SAST/DAST/DAST (built-in) |
| **Free private repos** | ✅ Unlimited | ✅ Unlimited |
| **Free CI minutes** | 2000 min/mo (Free) | 400 min/mo (Free) |
| **Marketplace** | Huge (Actions) | Growing |
| **Codespaces** | ✅ (60 hrs/mo free) | ✅ Web IDE |
| **AI assistant** | Copilot ($10/mo) | Duo AI |
| **Project mgmt** | Projects (basic) | Epics, Roadmaps (advanced) |
| **Community** | Larger | Smaller but active |
| **Best for** | Open source, large ecosystem | DevOps, self-hosting, all-in-one |

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────┐
│              GIT / GITHUB / GITLAB BEST PRACTICES             │
│                                                               │
│  COMMIT                                                       │
│  ✅ Conventional Commits (feat:, fix:, docs:, etc.)          │
│  ✅ Atomic commits (1 commit = 1 logical change)             │
│  ✅ Write imperative messages ("Add feature" not "Added")    │
│  ✅ Reference issues: "Closes #123"                          │
│                                                               │
│  BRANCHING                                                    │
│  ✅ main = production-ready                                  │
│  ✅ feature/xxx untuk fitur baru                             │
│  ✅ fix/xxx untuk bug fix                                    │
│  ✅ hotfix/xxx untuk urgent fix                              │
│  ✅ Delete branch setelah merge                              │
│                                                               │
│  PULL REQUEST / MERGE REQUEST                                │
│  ✅ PR kecil & focused (< 400 lines)                         │
│  ✅ Deskripsi jelas (what, why, how)                         │
│  ✅ Screenshot untuk UI changes                              │
│  ✅ Review dari minimal 1 orang                              │
│  ✅ CI harus pass sebelum merge                              │
│                                                               │
│  SECURITY                                                     │
│  ✅ JANGAN commit secrets/passwords                          │
│  ✅ Gunakan .gitignore                                       │
│  ✅ Scan secrets dengan git-secrets / trufflehog             │
│  ✅ Branch protection rules di main                          │
│  ✅ Require PR review sebelum merge                          │
│  ✅ Signed commits (git commit -S)                           │
│                                                               │
│  CI/CD                                                        │
│  ✅ Lint + Test + Build di pipeline                          │
│  ✅ Preview deployments untuk PR                             │
│  ✅ Automated security scanning                              │
│  ✅ Cache dependencies untuk build cepat                     │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Git Docs:** https://git-scm.com/doc
- **GitHub Docs:** https://docs.github.com
- **GitHub Actions:** https://docs.github.com/actions
- **GitHub CLI:** https://cli.github.com/manual
- **GitLab Docs:** https://docs.gitlab.com
- **GitLab CI/CD:** https://docs.gitlab.com/ee/ci/
- **Conventional Commits:** https://www.conventionalcommits.org
- **Pro Git Book:** https://git-scm.com/book/en/v2 (free)
- **Learn Git Branching:** https://learngitbranching.js.org (interactive tutorial)

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*

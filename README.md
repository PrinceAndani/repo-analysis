## Contributor: Prince | Roll No: <YourRollNo>

### Repository Analysis

**Framework Versions (from package.json)**
- React: ^19.2.6
- Vite: ^8.0.12
- TypeScript: ~6.0.2
- ESLint: ^10.3.0
- React Compiler: babel-plugin-react-compiler ^1.0.0

**CI/CD Workflow Analysis (.github/workflows/ci-cd.yml)**
- Workflow name: My Simple CI-CD Pipeline
- Triggers on: push to main, pull_request targeting main
- Job `test-and-deploy` runs: lint → test → build → deploy
- This job acts as a merge gate — PRs cannot merge into main until this job passes

### Git Concepts

**Fork vs Clone**
Fork = server-side copy under your GitHub account.
Clone = pulling that copy down to your local machine.

**Branching**
`git checkout -b branchname` creates and switches to a new isolated branch.

**Staging & Committing**
`git add .` stages changes. `git commit -m "message"` saves a local snapshot.

**Pushing**
`git push origin branchname` sends your branch to GitHub.

**Pull Request**
A PR is a formal request to merge your branch into another branch (usually main).
It triggers CI checks and allows review before merging.
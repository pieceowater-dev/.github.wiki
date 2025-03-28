# Repository Contribution Guide

## Table of Contents
1. [Git Flow](#git-flow)
   - [Main Branches](#main-branches)
   - [Release Branches](#release-branches)
   - [Working with Feature and Hotfix Branches](#working-with-feature-and-hotfix-branches)
   - [Commit Message Format](#commit-message-format)
   - [Task Workflow](#task-workflow)
   - [Testing](#testing)
   - [Recommendations for the `dev` Branch](#recommendations-for-the-dev-branch)
   - [Advantages](#advantages)
2. [Trunk Based Development](#trunk-based-development)
   - [Main Branches](#main-branches-1)
   - [Working with Feature and Hotfix Branches](#working-with-feature-and-hotfix-branches-1)
   - [Commit Message Format](#commit-message-format-1)
   - [Task Workflow](#task-workflow-1)
   - [Testing](#testing-1)
   - [Advantages of Trunk Based Development](#advantages-of-trunk-based-development)
3. [Comparison of Git Flow and Trunk Based Development](#comparison-of-git-flow-and-trunk-based-development)

---

## Git Flow

### Main Branches
- `main`: the main branch containing stable production-ready code.
- `dev`: the branch for integrating changes intended for the next release.
- `test`: the branch for testing release changes.

### Release Branches
- `release/*`: branches intended for preparing and testing releases.
  - Example: `release/generic:v1.0.0` for a general release or `release/somePartnerAlt1:v1.0.1` for a partner-specific release.
- After completion, the release branch is merged into `main` and `dev`.

```
main
  |
  |----------> release/* ----------> main
  |              |
  |              |
  |              v
  |----------> test ---------------> main
  |              ^
  |              |
  |----------> dev ----------------> release/*
                 ^
                 |
                 |---------------------> feat/* or hotfix/*
```

### Working with Feature and Hotfix Branches
1. **Creating a New Branch**:
   - For developing a new feature or fix, create a branch from `dev`:
     ```bash
     git checkout -b feat/yourFeatureName dev
     ```

2. **Regular Updates from `dev`**:
   - Regularly synchronize your branch with the latest state of `dev`:
     ```bash
     git pull origin dev
     ```
   - This minimizes the risk of conflicts during merging.

3. **Sync Before Creating a Pull Request**:
   - Ensure your branch is fully synchronized with `dev` before creating a Pull Request:
     ```bash
     git pull origin dev
     git push origin feat/yourFeatureName
     ```

4. **Creating a Pull Request**:
   - After completing your work, create a Pull Request to the appropriate release branch (e.g., `release/generic:v1.0.0`).

### Commit Message Format
- **For Adding New Features**:
  ```
  feat: brief description of the added feature

  detailed description of changes
  ```
- **For Fixing Bugs**:
  ```
  fix: brief description of the fix

  detailed description of changes
  ```

### Task Workflow
1. **Task Statuses**:
   - `backlog`: the task is in the backlog.
   - `todo`: the task is ready to start.
   - `in progress`: the task is in progress (a branch is created, e.g., `feat/someNewFunc`).
   - `testing`: the task is being tested (testing is performed on the feature branch).
   - `rework`: the task is returned for rework after failed testing.
   - `code review`: the task is under code review before merging.
   - `pre-deploy`: the task undergoes smoke testing on the release branch.
   - `done`: the task is completed, and changes are merged into `main`.

2. **Step-by-Step Process**:
   - **Step 1**: Move the task from `backlog` to `todo`.
   - **Step 2**: Move the task to `in progress` and create a branch:
     ```bash
     git checkout -b feat/someNewFunc dev
     ```
   - **Step 3**: Regularly update your branch:
     ```bash
     git pull origin dev
     ```
   - **Step 4**: After completing the work, move the task to `testing` and test the changes on the feature branch.
   - **Step 5**: If testing fails, move the task to `rework` and make the necessary fixes.
   - **Step 6**: After successful testing, create a Pull Request to the release branch and move the task to `code review`.
   - **Step 7**: After successful code review, move the task to `pre-deploy` and perform smoke testing on the `test` branch.
   - **Step 8**: After successful testing, merge the changes into `dev` and `main`, and move the task to `done`.

### Testing
1. **Testing on the Feature Branch**:
   - All changes must be tested on the feature branch before creating a Pull Request.
2. **Smoke Testing**:
   - After merging changes into the release branch, perform smoke testing on the `test` branch.

---

### Recommendations for the `dev` Branch
1. **Regular Updates from `dev`**:
   - Regularly pull changes from the `dev` branch during development:
     ```bash
     git pull origin dev
     ```
   - This ensures your branch remains up-to-date and reduces the likelihood of conflicts.

2. **Example Workflow**:
   - Create a new branch for development:
     ```bash
     git checkout -b feat/addNewButton dev
     ```
   - Regularly update your branch:
     ```bash
     git pull origin dev
     ```
   - Before creating a Pull Request, ensure synchronization:
     ```bash
     git pull origin dev
     git push origin feat/addNewButton
     ```

---

### Advantages
- Regular updates from `dev` help avoid merge conflicts.
- Using release branches simplifies release management and testing.
- A clear task workflow ensures transparency and predictability in development.
- This document standardizes the workflow, ensuring consistency across the team.

---

## Trunk Based Development

### Main Branches
- `main`: the single main branch containing stable production-ready code.
- `dev`: the branch for integrating changes, used by developers for preliminary functionality checks.
- `test`: the branch for testing changes, used by testers before merging into `main`.
- `feature/*`: short-lived branches for developing new features or fixes.

```
main
  |
  |--------> test --------------> main
  |            ^
  |            |
  |--------> dev ---------------> test
               ^
               |
               |---------> feature/*
```

### Working with Feature and Hotfix Branches
1. **Creating a New Branch**:
   - For developing a new feature or fix, create a short-lived branch from `dev`:
     ```bash
     git checkout -b feature/yourFeatureName dev
     ```

2. **Regular Updates from `dev`**:
   - Regularly synchronize your branch with the latest state of `dev`:
     ```bash
     git pull origin dev
     ```
   - This minimizes the risk of conflicts during merging.

3. **Merging into `dev`**:
   - After completing your work, create a Pull Request to the `dev` branch for preliminary review.

4. **Testing in `test`**:
   - After successful merging into `dev`, test the changes on the `test` branch. Create a Pull Request from `dev` to `test`:
     ```bash
     git checkout test
     git merge dev
     git push origin test
     ```

5. **Merging into `main`**:
   - After successful testing, merge the changes into `main`:
     ```bash
     git checkout main
     git merge test
     git push origin main
     ```

6. **Deleting the Branch**:
   - After merging the Pull Request, delete the short-lived branch:
     ```bash
     git branch -d feature/yourFeatureName
     git push origin --delete feature/yourFeatureName
     ```

### Commit Message Format
- **For Adding New Features**:
  ```
  feat: brief description of the added feature

  detailed description of changes
  ```
- **For Fixing Bugs**:
  ```
  fix: brief description of the fix

  detailed description of changes
  ```

### Task Workflow
1. **Task Statuses**:
   - `backlog`: the task is in the backlog.
   - `todo`: the task is ready to start.
   - `in progress`: the task is in progress (a branch is created, e.g., `feature/someNewFunc`).
   - `testing`: the task is being tested on the `test` branch.
   - `rework`: the task is returned for rework after failed testing.
   - `code review`: the task is under code review before merging.
   - `done`: the task is completed, and changes are merged into `main`.

2. **Step-by-Step Process**:
   - **Step 1**: Move the task from `backlog` to `todo`.
   - **Step 2**: Move the task to `in progress` and create a branch:
     ```bash
     git checkout -b feature/someNewFunc dev
     ```
   - **Step 3**: Regularly update your branch:
     ```bash
     git pull origin dev
     ```
   - **Step 4**: After completing the work, move the task to `testing` and test the changes on the `test` branch.
   - **Step 5**: If testing fails, move the task to `rework` and make the necessary fixes.
   - **Step 6**: After successful testing, create a Pull Request to the `main` branch and move the task to `code review`.
   - **Step 7**: After successful code review, merge the changes into `main`, and move the task to `done`.

### Testing
1. **Testing on the Feature Branch**:
   - All changes must be tested on the feature branch before creating a Pull Request.
2. **Testing on the `test` Branch**:
   - After merging changes into `dev`, perform testing on the `test` branch.
3. **Integration Testing**:
   - After merging changes into `main`, perform integration testing.

---

### Advantages of Trunk Based Development with Test and Development Branches
- **Change Isolation**: Developers and testers work in separate branches, not affecting `main`.
- **Flexibility**: Allows testing changes before they reach production.
- **CI/CD Compatibility**: Changes go through multiple verification stages, reducing the risk of production errors.
- **Feature Toggles (Flags)**: Use feature toggles to enable or disable features in production without requiring code changes or deployments.
- **Branch by Abstraction**: Implement changes incrementally by abstracting new functionality behind interfaces, reducing the need for long-lived branches.
- **Continuous Code Review**: Encourage frequent and incremental code reviews to maintain code quality and ensure faster feedback loops.

---

## Comparison of Git Flow and Trunk Based Development

### Git Flow

**Pros**:
1. **Clear Branch Structure**:
   - Suitable for projects with long development cycles.
   - Release branches isolate release preparation from main development.
2. **Convenient for Large Teams**:
   - Developers can work on multiple features and releases simultaneously.
3. **Quality Control**:
   - Testing on `test` and `release/*` branches reduces the likelihood of production errors.

**Cons**:
1. **Complex Branch Management**:
   - A large number of branches can complicate the process, especially for small teams.
2. **Long Development Cycles**:
   - Suitable for projects with infrequent releases but may be excessive for frequent updates.
3. **Conflict Risk**:
   - Long-lived branches increase the likelihood of merge conflicts.

---

### Trunk Based Development

**Pros**:
1. **Simple Structure**:
   - Only `main`, `dev`, `test`, and short-lived branches are used, simplifying the process.
2. **Fast Integration**:
   - Changes quickly reach `main`, ideal for Continuous Integration/Continuous Deployment (CI/CD).
3. **Conflict Minimization**:
   - Short-lived branches and regular updates from `dev` or `main` reduce conflict risks.
4. **Testing Flexibility**:
   - The presence of `dev` and `test` branches allows isolating changes for developers and testers.

**Cons**:
1. **Requires Discipline**:
   - Regular branch updates and frequent merges require strict adherence to processes.
2. **Less Release Isolation**:
   - No dedicated branch for release preparation, which may be inconvenient for large projects.
3. **Not Suitable for All Teams**:
   - May be challenging for teams accustomed to long development cycles.

---

### When to Use?

| Criterion                          | Git Flow                              | Trunk Based Development              |
|------------------------------------|---------------------------------------|---------------------------------------|
| **Team Size**                      | Large teams                           | Small and medium teams                |
| **Release Frequency**              | Infrequent releases                   | Frequent releases                     |
| **Project Complexity**             | Complex projects with long cycles     | Simple or fast-evolving projects      |
| **CI/CD Support**                  | Limited                               | Excellent                             |
| **Release Isolation**              | High                                  | Low                                   |
| **Branch Management**              | Complex                               | Simple                                |

---

### Recommendations
- Use **Git Flow** if your project has long development cycles, complex releases, or requires strict release isolation.
- Choose **Trunk Based Development** if you want to speed up development, release frequently, and actively use CI/CD.

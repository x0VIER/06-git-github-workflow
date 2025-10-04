# Lab 06: Version Control with Git & GitHub Workflow

## Overview

This lab focuses on mastering Git for version control and understanding collaborative workflows on GitHub. Participants will practice advanced Git commands, branching strategies, and pull request processes, demonstrating their ability to manage code effectively in a team environment.

## Technologies Used

*   Git
*   GitHub
*   Command Line Interface (CLI)

## Learning Objectives

Upon completion of this lab, you will be able to:

*   Initialize and manage Git repositories.
*   Understand and apply various Git commands for staging, committing, and viewing history.
*   Implement effective branching strategies (e.g., Git Flow, GitHub Flow).
*   Perform merges and rebase operations to integrate changes.
*   Collaborate using GitHub features like pull requests, code reviews, and issue tracking.
*   Resolve merge conflicts efficiently.

## Lab Structure

```
.gitignore
README.md
project_files/ # A simple project to apply Git to
└── index.html
└── style.css
└── script.js
```

## Setup Instructions

1.  **Install Git:** Ensure Git is installed on your local machine. You can download it from [git-scm.com](https://git-scm.com/downloads).
2.  **Create a GitHub Account:** If you don't have one, sign up at [github.com](https://github.com/).
3.  **Configure Git:** Set your user name and email:
    ```bash
    git config --global user.name "Your Name"
    git config --global user.email "your_email@example.com"
    ```
4.  **Clone this Repository:**
    ```bash
    git clone https://github.com/your-username/06-git-github-workflow.git
    cd 06-git-github-workflow
    ```

## Lab Tasks

### Task 1: Basic Git Operations & Initial Commit

*   Initialize a new Git repository in the `project_files/` directory.
*   Add the initial project files (`index.html`, `style.css`, `script.js`).
*   Make your first commit with a descriptive message.
*   Connect your local repository to a new remote repository on GitHub.
*   Push your initial commit to GitHub.

### Task 2: Branching Strategy & Feature Development

*   Create a new branch (e.g., `feature/add-navbar`) for developing a new feature.
*   Make changes to `index.html` and `style.css` to add a navigation bar.
*   Commit these changes to your feature branch.
*   Create another branch (e.g., `feature/add-footer`) and add a footer to `index.html` and `style.css`.
*   Commit these changes to the second feature branch.

### Task 3: Merging & Conflict Resolution

*   Switch back to your `main` (or `master`) branch.
*   Merge `feature/add-navbar` into `main`.
*   Now, attempt to merge `feature/add-footer` into `main`. This should ideally create a merge conflict (if both branches modified the same lines in `index.html` or `style.css`).
*   Resolve the merge conflict manually.
*   Commit the resolved merge.

### Task 4: Pull Requests & Code Review Simulation

*   Create a new branch (e.g., `bugfix/fix-typo`).
*   Introduce a small typo in one of the project files and fix it on this branch.
*   Push the `bugfix/fix-typo` branch to GitHub.
*   Open a Pull Request (PR) on GitHub from `bugfix/fix-typo` to `main`.
*   (Self-review or ask a peer to review) Simulate a code review by adding comments to the PR.
*   Merge the PR after addressing any comments.

### Task 5: Rebasing (Optional/Advanced)

*   Create a new branch (e.g., `refactor/clean-code`).
*   Make several small, incremental commits to refactor some code in `script.js`.
*   Meanwhile, make a new commit directly to `main` (e.g., updating the `README.md`).
*   Rebase your `refactor/clean-code` branch onto `main` to incorporate the `main` changes cleanly.
*   Push the rebased branch (force push might be needed if already pushed).

## Expected Outcome

By the end of this lab, your GitHub repository will demonstrate a clear commit history, multiple branches, resolved merge conflicts, and a completed pull request. The `README.md` should document your process and link to your GitHub repository.

## Contribution

Feel free to fork this repository, implement your solutions, and submit pull requests. Constructive feedback and improvements are always welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.


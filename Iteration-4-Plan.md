---

##### Author: Pattharamon Dumrongkittikule 6610545472  
##### Revised: 14-09-2024

---

# Goal
Iteration 4 is to build a web application designed for creating, managing, responding to, and seeing the results of polls and surveys, exclusively for the KU community.

In this iteration, 

---

# Milestone
| Iteration | Milestone |
|:---------:|-----------|
|     4     | - List of polls displays all published polls, not just the newest polls. |
|           | - All questions are sorted by date, from the newest to the oldest. |
|           | - Create a GitHub Action to automatically run unit tests, and include a status badge in README.md after the title line. |
|           | - Review and revise all of the questions as needed. |
|           | - Review and revise README.md as needed. |
|           | - Installation.md containing instructions for how to install and configure this application. |
|           | - Using flake8 (with flake8-docstrings) to find and fix coding issues, incorrect docstrings, and unused imports. |
|           | - Create Data Fixtures (Data for Question and Choices only, Data for Votes, The auth.user data in a file data/users.json. |
|           | - Create a “Release Candidate” Tag and Request Peer Review. |
|           | - Resolve & Close All Issues of the application. |
|           | - Create a Release 1.0.0 and Tag on Github. |

---

# Features
1. List of polls displays all published polls.
2. All questions are sorted by date, from the newest to the oldest.

---

# Acceptance Criteria
## 1. Features
- List of polls displays all published polls.
- All questions are sorted by date, from the newest to the oldest.

## 2. Voting
- Every user must authenticate to be able to submit a vote or change their votes.
- Each authenticated user gets only one vote per poll.
- An authenticated user can change their vote on the poll during the voting period, the new vote replaces the old vote.
- If an authenticated user selects a poll they have already voted on, the list of choices shows which choice they previously selected.
- When an authenticated user submits a vote, there is a visual confirmation of their vote.

## 3. Logging
- Log important events: login, logout, failed login, and submitting a vote.

---

---

##### Author: Pattharamon Dumrongkittikule 6610545472  
##### Revised: 08-09-2024

---

# Goal
Iteration 3 is to build a web application designed for creating, managing, responding to, and seeing the results of polls and surveys, exclusively for the KU community.

In this iteration, users must authenticate to submit a vote or change their votes, each authenticated user gets only one vote per poll and can only change their vote during the voting period (the new vote will replace the old vote), the application shows a visual confirmation of which choice is previously selected when voting and changing the vote, users can login and logout, and a link for login or logout is shown on all web pages.

---

# Milestone
| Iteration | Milestone |
|:---------:|-----------|
|     3     | - The revised domain class model that includes users and votes owned by each user is recorded on the Project Wiki. |
|           | - The application only allows authenticated users to vote and change their votes. |
|           | - Each authenticated user can only get one vote per poll. |
|           | - An authenticated user can change their vote on the poll during the voting period, and the new vote must replace the old vote. |
|           | - If an authenticated user selects a poll they have already voted on, the list of choices must show their previously selected. |
|           | - When an authenticated user submits a vote, there is a visual confirmation of their vote. |
|           | - Every user can login and logout. |
|           | - On all web pages, a link for login or logout must be shown. |
|           | - Log important events: login, logout, failed login, and submitting a vote. |

---

# Features
1. Every user must authenticate to be able to submit a vote or change their votes.
2. Each authenticated user gets only one vote per poll.
3. An authenticated user can change their vote on the poll during the voting period, the new vote replaces the old vote.
4. If an authenticated user selects a poll they have already voted on, the list of choices shows which choice they previously selected.
5. When an authenticated user submits a vote, there is a visual confirmation of their vote.
6. Every user can login and logout.
7. A link for login or logout is shown on all web pages.
8. Log important events: login, logout, failed login, and submitting a vote.

---

# Acceptance Criteria
## 1. Users Interface
### 1. Display of Polls and Surveys
- The application must display a list of active poll and survey questions on the main page in Users Interface.
- Each poll and survey question is displayed with its multiple-choice options.
- Questions that are not active must not be visible to users.

### 2. Voting System
- Users must be able to select a question from the list and view its detail page with available choices.
- Users must be able to vote for any choice in the question.
- Upon submitting a vote, the total count for the selected choice must be updated and visible to the user immediately.
- Users should not be able to vote more than once for the same question.

## 2. Admin Interface
- Admin Interface must allow administrators to add new poll and survey questions.
- Administrators must be able to modify existing questions and their choices.
- The admin interface must support setting and updating the start date for questions.

## 3. Error Handling
- The application must handle and display user-friendly error messages for invalid actions, such as creating a question without setting a start date.

---

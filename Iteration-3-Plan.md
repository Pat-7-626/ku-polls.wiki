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
|     3     | - Every user must authenticate to be able to submit a vote or change their votes. |
|           | - Each authenticated user gets only one vote per poll. |
|           | - An authenticated user can change their vote on the poll during the voting period, the new vote replaces the old vote. |
|           | - If an authenticated user selects a poll they have already voted on, the list of choices shows which choice they previously selected. |
|           | - When an authenticated user submits a vote, there is a visual confirmation of their vote. |
|           | - Every user can login and logout. |
|           | - A link for login or logout is shown on all web pages. |
|           | - Log important events: login, logout, failed login, and submitting a vote. |

---

# Features
1. The application displays a list of poll and survey questions with multiple choices.
2. Users can select a question and select "vote" for a choice. The vote is added to the total for that choice.
3. Users can see the total votes for each choice in a question.
4. Each poll and survey question has a start date and is visible only on or after this date.
5. Questions and choices can be added or changed using the admin interface.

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

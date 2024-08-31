---

##### Author: Pattharamon Dumrongkittikule 6610545472  
##### Revised: 01-09-2024

---

# Goal
Iteration 2 is to build a web application designed for creating, managing, responding to, and seeing the results of polls and surveys, exclusively for the KU community.

In this iteration, the application displays the end date of each question, the polling period setting has a default for the start date, and the navigating setting and the appearance have improvements.

---

# Milestone
| Iteration | Milestone |
|:---------:|-----------|
|     2     | - The application displays the end date of each question. |
|           | - If the end date is null, voting is allowed anytime after the start date. |
|           | - The start date has a default start date, which is the current date and time. |
|           | - 'is_published' returns True if the current date-time is on or after the question’s start date, use a local date/time. |
|           | - 'can_vote' returns True if voting is allowed for this question. |
|           | - Unit tests for 'can_vote' and 'is_published'. |
|           | - If an unallowed voting poll detail page is navigated, redirect to the polls index and show an error message on the index page. |
|           | - The website's base URL goes to the polls index page. |
|           | - 'Back to List of Polls' link on the polls detail page and voting results page. |
|           | - 'Vote again' link removal. |
|           | - 'Results' link for each question on the polls index page and the poll detail page. |
|           | - the appearance's improvements. |
|           | - Externalizing configuration data in settings.py. |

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

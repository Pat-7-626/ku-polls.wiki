***

##### Author: Pattharamon Dumrongkittikule 6610545472  
##### Revised: 25-08-2024

***

# Goal
Iteration 1 is to build a web application designed for creating, managing, responding to, and seeing the results of polls and surveys, exclusively for the KU community.

In this iteration, the application displays a list of poll and survey questions with multiple choices, each poll and survey question has a start date and is visible only on or after this date, questions and choices can be added or changed using the admin interface, users can select a question and select "vote" for a choice, users can see the total votes for each choice in a question, and the vote is added to the total for that choice.

***

# Milestone
| Iteration | Milestone |
|:---------:|-----------|
|     1     | - The application displays a list of active poll and survey questions and detail pages with the choices for each question. |
|           | - Any users can select and submit a choice (vote) for each available question. |
|           | - The application shows the accurate total votes for each choice in each question. The results are persistent across app restarts. |
|           | - Each question has a start date and is visible for users only on or after this date. |
|           | - Admin can add and change questions and choices through the admin interface. |

***

# Features
1. The application displays a list of poll and survey questions with multiple choices.
2. Users can select a question and select "vote" for a choice. The vote is added to the total for that choice.
3. Users can see the total votes for each choice in a question.
4. Each poll and survey question has a start date and is visible only on or after this date.
5. Questions and choices can be added or changed using the admin interface.

***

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

***


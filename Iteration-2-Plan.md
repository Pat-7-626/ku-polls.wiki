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
1. The default start date is the current date and time.
2. The application has an end date, if it is null, then voting is allowed anytime after the start date.
3. Users can not vote for questions that are not opened yet or have already ended.
4. Users can click 'Back to List of Polls' and 'Results'.
5. The application's appearance has been improved.

---

# Acceptance Criteria
## 1. The polling period setting.
- The application displays the end date of each question.
- If the end date is null, voting is allowed anytime after the start date.
- The start date has a default start date, which is the current date and time.

## 2. Voting System
- 'is_published' returns True if the current date-time is on or after the question’s start date, use a local date/time.
- 'can_vote' returns True if voting is allowed for this question.
- Users can not vote for questions that are not opened yet or have already ended.
- Having unit tests for 'can_vote' and 'is_published'.
- If an unallowed voting poll detail page is navigated, redirect to the polls index and show an error message on the index page.

## 3. Navigation Improvements
- The website's base URL goes to the polls index page.
- 'Back to List of Polls' link on the polls detail page and voting results page.
- 'Vote again' link removal.
- 'Results' link for each question on the polls index page and the poll detail page.

## 4. The Appearance's Improvements
- Make the choice text and votes line up in columns (use a table or CSS).
- Remove the bullets.
- Remove the word 'votes' after the count.

## 5. Externalize configuration data
- Add python-decouple to the project.

---

***

##### Author: Pattharamon Dumrongkittikule 6610545472  
##### Revised: 25-08-2024

***

# Project Background
Polls and surveys are often required by KU staff and students and are normally used only within the KU community. A poll is a method used to gather opinions, preferences, decisions, and feedback from a group of people. Polls have various types, including:
- **Single-Choice Polls**: Respondents only select one option from a list of answers.
- **Multiple-Choice Polls**: Respondents can select multiple options from a list of answers.
- **Rating Polls**: Respondents rate options on a scale, usually from 1 to 5.
- **Ranked Choice Polls**: Respondents rank options in order of preference.
- **Open-Ended Polls**: Respondents provide their answers in a free-text format.

There are existing platforms for creating and managing polls and surveys, including:
- **Google Forms**: Offer many types of polls, free and easy to use, and integrates seamlessly with Google Drive.
- **SurveyMonkey**: Similar to Google Form but with better formatting and design options. It is a commercial product with limits on free forms.
- **Microsoft Forms**: Provide basic survey and poll options. It is more limited in features compared to Google Forms SurveyMonkey and but integrates well with other Microsoft products.

## Objectives
To create a Django web application named “KU Polls” for conducting polls and surveys, exclusively for the KU community.

## Stakeholders and their Goals
| Stakeholders | Goals |
|:-------------|:------|
| KU Poll and Survey Creators (KU Users) | - Query preferences or opinions of the KU community members through creating polls and surveys. |
|| - View the responses to the publicly available polls and surveys and the polls and surveys they have created. |
| KU Poll and Survey Participants (KU Users) | - Participate in KU polls and surveys by responding. |
|| - View the responses to the publicly available polls and surveys and the polls and surveys they have participated in. |
| Non-KU Users| - View the responses to the publicly available polls and surveys. |

***

# Vision
This product was built to be a web application designed for creating, managing, responding to, and seeing the results of polls and surveys, exclusively for the KU community.

***

# Scope

## In Scope
 - **Poll and Survey Creation**: KU Poll and Survey Creators create polls and surveys.
 - **Poll and Survey Management**: KU Poll and Survey Creators manage polls and surveys, specify a polling period (Optional), and edit their polls and surveys.
 - **Poll and Survey Response**: KU Poll and Survey Participants respond and change their responses to polls and surveys during their polling period.
 - **Poll and Survey Viewing**: Every user can view the responses to the publicly available polls and surveys, KU Poll and Survey Creators can also view the responses to the polls and surveys they have created, and KU Poll and Survey Participants can also view the responses to the polls and surveys they have participated in.
 - **User Authorization**: Only KU users can create, manage, and respond to polls and surveys.
 - **Data Privacy and Security**: Non-KU users can't view the responses to the privately available polls and surveys.

## Out of Scope (will not be developed)
 - **Integration with existing KU systems**
 - **Advanced Response Analyzation**

***

# List of Features
- The type of polls and surveys available in the product is Single-Choice Polls.
- KU Poll and Survey Creators can create, edit, and set a polling period (Optional) for polls and surveys.
- KU Poll and Survey Participants can respond and change their responses to KU polls and surveys during their polling period.
- Every user (KU Poll and Survey Creators, KU Poll and Survey Participants, and Non-KU Users) can view the responses to the publicly available polls and surveys.
- KU Poll and Survey Creators can view the responses to the polls and surveys they have created.
- KU Poll and Survey Participants can view the responses to the polls and surveys they have participated in.
- Responses or changes to responses of polls and surveys are not allowed after their end date.
- Polls and surveys are not allowed to be viewed before their start date.
- Only KU users can participate in Poll and Survey Creation, Poll and Survey Management, and Poll and Survey Response.

***

# Additional Detail
- A polling period is optional, each poll and survey can have a specific start and end date. If the start date is not specified, the poll immediately opens. If the end date is not specified, the poll remains open.
- Polls and surveys are not visible before their start date.
- Responding or modifying an existing response to polls and surveys is not allowed after their end date.
- Polls and surveys and their results can be viewed even after their end date.

***

# Risks
- Must ensure that the results of polls and surveys are accurate.
- Must ensure that only KU users can create, respond, and edit responses.

***

# Alternative Solutions
There are various free and paid applications for creating and managing polls and surveys as described in the [Project Background](https://github.com/Pat-7-626/ku-polls/wiki/Vision-and-Scope#project-background).

***

# Optional Features For Staged Release
- Adding more types of polls and surveys, for example, Multiple-Choice Polls, Rating Polls, and Open-Ended Polls.
- KU Users can create a group of polls and surveys.
- Use OAuth for authentication as an alternative.

***
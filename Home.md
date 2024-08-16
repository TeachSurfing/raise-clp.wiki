# About The Project
The Custom Learning Planner Tool (CLP Tool) is an open source software developed within the EU Erasmus+ program "Young Refugees AI Student Empowerment Program". Born out of the need to improve the personalization of online courses for learners, this tool enables educators to digitize and automate their educational coaching activities. By collecting and analyzing user data, it takes the first steps towards building an AI-based decision-making system to personalize the learning experience.

## Technical Landscape
The CLP tool, our open source project, is available on [GitHub](https://github.com/TeachSurfing/raise-clp). The beta version of the tool integrates [Paperform](https://paperform.co/) for survey creation and [Learnpress](https://thimpress.com/learnpress/), a Wordpress-based Learning Management System plugin, for importing course structures. Future development aims to support course structure entry and survey creation in a more versatile way, ensuring that educators aren't limited to specific technologies or platforms.

# How the Custom Learning Planner (CLP Tool) Works
## Overview
The Custom Learning Planner (CLP Tool) provides both technical and pedagogical support to educators, enabling them to develop questionnaires and set decision rules. These rules tailor a Learning Plan to match each learner's background, interests, and prior knowledge. 
The CLP Tool aims to streamline educators' tasks and enhance their impact through automation, providing students with immediate, customized learning experiences. This approach increases engagement by delivering precisely the content they need. The long-term goal is to use the data collected to develop an AI-based educational coach, further innovating learning approaches.

## Learning Planner and Custom Learning Plan
A key component of the CLP Tool is the "Learning Planner." It receives the course structure and questionnaire data as inputs.  Afterwards the educators can define rules which determine which parts of the course should be included or excluded from a student's "Custom Learning Plan", based on their answer to specific questions. For example, if a student answers Question 1 and 2 correctly, then they know the content of Chapter A, hence Chapter A will be marked as “optional” in their “Custom Learning Plan”. Hence Custom Learning Plan is a subset of the course content which is relevant to the students unique  background, interests, and prior knowledge.

## Functionality
Once the CLP Tool is set up and configured, students can enroll in a course, complete a survey, and immediately receive a Custom Learning Plan. This plan is displayed in their online course and also emailed to them. Additionally the Educator receives a copy of the questionnaire results and the recommended Custom Learning Plan, enabling them to monitor and assess the effectiveness of the personalized learning experience provided to the learner.

# Technical Overview
The CLP tool, our open source project, is available on [GitHub](https://github.com/TeachSurfing/raise-clp). The beta version of the tool integrates [Paperform](https://paperform.co/) for questionnaire  creation and [Learnpress](https://thimpress.com/learnpress/), a Wordpress-based Learning Management System plugin, for importing course structures. Future development aims to support course structure entry and questionnaire  creation in a more versatile way, ensuring that educators aren't limited to specific technologies or platforms.

The Custom Learning Planner system consists of the setting up and orchestration of several different services and software tools.

## CLP Tool (Core Service)
The core service first has to collect schema data from all the input generating services. It needs to know the schema of the questionnaire data, as well as the structure of the chapters and units of the LearnPress course. After collecting this information it can show the “Learning Planner”, where the Educator can generate the rules that will create the “Custom Learning Plan”.

Once a user submits their questionnaire, the core service will return the “Custom Learning Plan” to the Learnpress, and also it will send out an email notification to the user including teh “Custom Learning Plan”.

## Questionnaire (Paperform)
In order to collect information about the previous knowledge of the participants, we are using [Paperform](https://paperform.co/) to create an interactive questionnaire. All the data collected by the questionnaire will then be sent to the Core Service.

## Online Course (LearnPress)
[Learnpress](https://thimpress.com/learnpress/) is a Wordpress-based Learning Management System plugin which contains the online course. This service both generates input for the Core Service, because it provides the Chapters and Units existing in the course. After a student finishes the questionnaire it will show the recommendations derived from their answer in the course.

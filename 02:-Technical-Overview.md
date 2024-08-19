The CLP tool, our open source project, is available on [GitHub](https://github.com/TeachSurfing/raise-clp). The beta version of the tool integrates [Paperform](https://paperform.co/) for questionnaire  creation and [Learnpress](https://thimpress.com/learnpress/), a Wordpress-based Learning Management System plugin, for importing course structures. Future development aims to support course structure entry and questionnaire  creation in a more versatile way, ensuring that educators aren't limited to specific technologies or platforms.

The Custom Learning Planner system consists of the setting up and orchestration of several different services and software tools. 
This diagram shows the technical overview and user interaction with the CLP tool. 

<kbd>![Technical-overview](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/CLP-Tool-Technical-Overview.png)</kbd>

This section introduces the key building blocks and input/output data in the CLP Technical Landscape tool.

# CLP Tool (Core Service)
The core service first has to collect schema data from all the input generating services. It needs to know the schema of the questionnaire data, as well as the structure of the chapters and units of the LearnPress course. After collecting this information it can show the “Learning Planner”, where the Educator can generate the rules that will create the “Custom Learning Plan”.

Once a user submits their questionnaire, the core service will return the “Custom Learning Plan” to the Learnpress, and also it will send out an email notification to the user including teh “Custom Learning Plan”.

# Questionnaire (Paperform)
In order to collect information about the previous knowledge of the participants, we are using [Paperform](https://paperform.co/) to create an interactive questionnaire. All the data collected by the questionnaire will then be sent to the Core Service.

# Online Course (LearnPress)
[Learnpress](https://thimpress.com/learnpress/) is a Wordpress-based Learning Management System plugin which contains the online course. This service both generates input for the Core Service, because it provides the Chapters and Units existing in the course. After a student finishes the questionnaire it will show the recommendations derived from their answer in the course.

# Requirement - Deploy CLP Tool
Before you start with the technical setup, follow the instructions on [GitHub](https://github.com/TeachSurfing/raise-clp) to deploy your CLP Tool. Once the CLP Tool is running on your domain, you will be able to access the CLP Tool from your defined domain.

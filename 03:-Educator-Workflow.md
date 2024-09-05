On this page, we take a deep dive into the Educator Journey of interacting with the CLP tool.

<kbd>![Educator Journey](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/Educator-workflow.png)</kbd>

Before diving into the Educator Journey, it's important to ensure that all technical prerequisites are met. Administrators need to follow the technical guidelines to set up the necessary tools for educators. This includes configuring Paperform, LearnPress/WordPress, and the Custom Learning Planner (CLP) tool application. Detailed instructions for the technical setup and preparation are provided in the Administrator Workflow section of this wiki.

# Step 1: Create an online course
Welcome to the first step of using the Custom Learning Planner tool designed for educators. As an educator, you might have already designed your e-learning course content. However, if you're looking for additional inspiration and insights on creating brain-stimulating online learning courses, we have some valuable resources to recommend.

**Video guide:** In collaboration with Pädagogische Hochschule Heidelberg and Vilnius University, we have developed a comprehensive video that outlines our 9-step approach to designing and implementing brain-stimulating online learning content. This approach is based on our extensive research and experience. Watch the video to learn more about how to create impactful online courses:
[Watch the Recording: 9-Step Approach to Designing Online Courses](https://vimeo.com/767059332)

**Publication:** To gain a deeper understanding of our methods and the principles behind creating engaging online content, we recommend reading our publication in the Journal of Social Science and Humanities (JSSH). This paper discusses a specific use case where we developed brain-stimulating online learning content for young migrants and refugees.
[Read the publication: “The creation of brain-stimulating online learning content for a young migrant and refugee project”](https://www.mjsshonline.com/index.php/journal/article/view/252/)

# Step 2: Prepare a custom planner questionnaire
In this step, you will learn how to prepare a custom planner questionnaire using Paperform. This involves reviewing guidelines, drafting your questions, and implementing them in the Paperform tool. Follow these sub-steps to ensure a well-structured and effective questionnaire.

Sub-Steps:
1. Review the Guide: Begin by reading our presentation prepared by Nele Rohde from PHH on [How to Create a Questionnaire](https://drive.google.com/file/d/11TuZez0zJ9H7zt3rpmrLyvxskkVqlf8s/view?usp=sharing). This guide offers valuable tips and best practices for designing your questions and questionnaire logic.

2. Develop your questions and determine the logic that best suits your needs. Let’s assume we have an online course titled "Social Media Marketing for Event Promotion" with two chapters: “Chapter A: Learn how to use social media” and “Chapter B: Learn how to promote an event.” For each chapter, create specific questions and set rules and question types to determine which chapter the learner can skip based on their previous knowledge and expertise.
Here is an example of a Questions to Rules Mapping table for our example course:



  | Chapter | Question | Rule | Question type
-- | -- | -- | -- | --
1 | Chapter A | Are you familiar with platforms like Instagram, Facebook, Twitter or TikTok? | If ranked >= 4 → The person can skip Chapter AIf rank < 4 → The person can't skip Unit Chapter A | RANKING 1-5
2 | Chapter B | But do you know what promotion is and how to promote events like your workshop? | If the person answered No → you can't skip Chapter BIf the person answered Yes → show question Chapter B | YES/NO
2.1 | Chapter B | Show me that you also know how to promote your workshop! According to the provided text, which of the following strategies is recommended for creating a promotion plan for your workshop?Focusing solely on one online channel to maximize visibility.Creating event pages only on LinkedIn and Facebook.Considering appropriate websites and social media platforms aligned with objectives.Planning promotion efforts just a week before the workshop. | If the person answers the question correctly (by selecting C) → you can skip Chapter BIf the person answered the question wrong → you can't skip Chapter B | MULTIPLE CHOICE


3. Implement Your Questions Using Paperform:
    * Login to Paperform: Use your credentials to access the Paperform account.
    * Access the Survey: Open the survey which was set up by the Administrator by following the instructions in the "[Step 1: Setup Paperform](https://github.com/TeachSurfing/raise-clp/wiki/02%E2%80%90Step-1:-Setup-Paperform)".
    * Start Implementing: Begin inputting your questions and logic into the Paperform survey.

By following these steps, you will efficiently create a custom planner questionnaire tailored to your course requirements.

# Step 3: Create your learning planner in CLP Tool
In this step, you will set up your learning planner within the CLP Tool. This involves logging in, viewing your course structure, and building queries to define which course units should be optional based on the rules you set. Follow these steps to ensure a smooth and effective setup.
1. Login to CLP Tool: 
    * Access the CLP tool and select your "Learning Planner" prepared by your Administrator as per the "[Step 3: Setup CLP Tool](https://github.com/TeachSurfing/raise-clp/wiki/02%E2%80%90Step-3:-Setup-CLP-Tool)"
    <kbd>![educator-workfow-step-3-1](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/educator-workfow-step-3-1.png)</kbd>

2. View Course Structure:
    * The chapters and units of the connected course will be displayed on the left.
    * Select each unit and specify rules to mark it as optional based on conditions you set.
    <kbd>![educator-workfow-step-3-2](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/educator-workfow-step-3-2.png)</kbd>

3. Build Queries:
    * Create a Group of Rules:
        * Select a unit (e.g., Chapter A) and click the "+GROUP" button in the "Build your Query" section to create a group of rules.
        * A "Group" allows you to combine multiple questions to decide if a unit should be optional.
    * Define Group Conditions:
        * Use AND if all rules must be true to hide the unit.
        * Use OR if any one rule can be true to hide the unit.
    * Set Rules:
        * Each group has three columns:
            * First Column: Choose a question from the Paperform questions.
            <kbd>![educator-workfow-step-3-3](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/educator-workfow-step-3-3.png)</kbd>
            * Middle Column: Define the condition for the student's answers.
            * Third Column: Enter the expected correct answer. For multiple choice questions, this will be pre-listed from Paperform.
    * After selecting a question, define the relevant conditions and expected answers. 

Consider these hints when setting up your rules for question types Matrix, Sorting and Multiple Choice:
* Matrix Questions: Input the indices of correct answers, separated by commas. Example for a 3x3 matrix: Correct indices: 2,1,3
* Sorting Questions: Enter the correct order of options, each on a new line. Example:
            Option B
            Option A
            Option C
* Multiple Choice Questions: For multiple selections, create several rules combined with AND to ensure all values are chosen.

By following these simplified steps, you can effectively create and manage your learning planner in the CLP tool, making the learning experience more personalized and effective for your students.

# Example rules
Let's take a look at our example rule mapping for the course on “Social media marketing for event promotion”, and elaborate how we implement each of the rules in the CLP tool:

Chapter A rule mapping:
  | Connection | INPUT/question | RULES | Question Type
-- | -- | -- | -- | --
1 | Chapter A | Are you familiar with platforms like Instagram, Facebook, Twitter or TikTok? | If ranked >= 4 🡪 The person can skip Chapter AIf rank < 4 🡪 The person can't skip Unit Chapter A | RANKING 1-5

Chapter A rule mapping implementation in CLP Tool:
<kbd>![educator-workfow-example-chapter-a-rule-mapping](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/educator-workfow-example-chapter-a-rule-mapping.png)</kbd>

Chapter B rule mapping:
  | Connection | INPUT/question | RULES | Question Type
-- | -- | -- | -- | --
2 | Chapter B | But do you know what promotion is, and how to promote events like your workshop? | If the person answered No –> you can't skip Chapter BIf the person answered Yes 🡪 show question Chapter B | YES/NO
2.1 | Chapter B | Show me that you also know how to create promotion for your workshop! Which of the following strategies are recommended for creating a promotions plan for your workshop, according to the provided text?Focusing solely on one online channel to maximise visibility.Creating event pages only on LinkedIn and Facebook.Considering appropriate websites and social media platforms aligned with objectives.Planning promotion efforts just a week before the workshop. | If the person answers the question correctly (by selecting C) 🡪 you can skip Chapter BIf the person answered the question wrong 🡪  you can't skip Chapter B | MULTIPLE CHOICE
Chapter B rule mapping implementation in CLP Tool:
<kbd>![educator-workfow-example-chapter-b-1-rule-mapping](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/educator-workfow-example-chapter-b-1-rule-mapping.png)</kbd>

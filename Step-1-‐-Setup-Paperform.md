# Requirement - Deploy CLP Tool
Follow the instructions on [GitHub](https://github.com/TeachSurfing/raise-clp) to deploy your CLP Tool. Once the CLP Tool is running on your domain, you will be able to access the CLP Tool from your defined domain.

# Step 1 - Setup Paperform
1. Create a free trial account with Paperform (no credit card required)
2. Log in to your account from the top right corner and select "Account Settings". 

<kbd>![Setup Paperform Step 2](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-paperform-step-2.png)</kbd>

3. Select the "Developer" tab from the left column. Then click on "Create Access Token". Enter a name for your Access Token, for example "CLP Tool". Then click Generate.

<kbd>![setup-paperform-step-3](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-paperform-step-3.png)</kbd>

4. Now copy your Access Token to a safe place because you will need it when you set up the CLP Tool in [Setup CLP Tool](https://docs.google.com/document/d/1vyKJlg2J8RaO1CpFdnSAkDhAJqbJXk5Fbdz7UClzZxA/edit#heading=h.uzj0x8ieb2l8).

5. Create a paper questionnaire and add the following 3 fields with "Question Type" hidden at the top of your questionnaire . These fields will be used by the CLP Tool to identify the user who completes the questionnaire  and communicate that to Learnpress.
* "Email Hidden with pre-fill key= email
* "Name Hidden" with pre-fill key= name
* "Id Hidden" with Pre-fill Key=id
<kbd>![setup-paperform-step-5](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-paperform-step-5.png)</kbd>

6. Select "Configure" from the top bar. And fill in the "Customize URL", for example call it "c3-template". Copy and save the “Customize URL”, you will need this name when you create your course in Learnpress.
<kbd>![setup-paperform-step-6](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-paperform-step-6.png)</kbd>

7. Click on the "After Submission" tab at the top of the page. In the "Emails" section we recommend that you add the email address of the instructor so that he/she will be notified every time the questionnaire is filled out. 

8. In the Integrations & Webhook section, add the CLP Tool URL. This URL directs the Paperform to submit the questionnaire results to the CLP Tool: https://<your-CLP-Tool-domain>/submission

<kbd>![setup-paperform-step-8](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-paperform-step-8.png)</kbd>

After the Administrator sets up the questionnaire, the Educator can start adding their questions following the guidance provided in Once the administrator has set up the questionnaire, the educator can begin adding questions, following the instructions in the [CLP Tool Handbook - Educator Guide](https://docs.google.com/document/d/18Xhye24YIlAHGWjtl9IdIn3HqHXvdE-KifOL0yEhpts/edit).




1. Access the CLP Tool: Open the CLP Tool URL that you set up in the "Deploy CLP Tool" step in your web browser.
2. Sign In: In the top right corner, click on “Sign In”. Click on “Not registered?” to create a new account.
3. Register: Fill in the required information and click on “Register”.
<kbd>![setup-clp-step-3](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-clp-step-3.png)</kbd>
4. Log In: Log in to the CLP Tool with your newly created account.
5. Create a New Learning Plan: On your home page, click on “NEW LEARNING PLAN”.
<kbd>![setup-clp-step-5](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-clp-step-5.png)</kbd>
6. Fill in the Required Information:
  * Name Your Learning Planner: Provide a name for your learning planner.
  * Add the Course URL: Enter the course URL in the following format: `<your-learnpress-website-domain>/wp-json/learnpress/v1/courses/<course-post-id>`
    * The <course-post-id> is the course “Post ID” you saved in the [Setup Wordpress/Learnpress](https://docs.google.com/document/d/1vyKJlg2J8RaO1CpFdnSAkDhAJqbJXk5Fbdz7UClzZxA/edit#heading=h.1c29tma9q4t9) section.
    * Example: https://c3.teachsurfing.com/wp-json/learnpress/v1/courses/24217
  * Test Your URL: Verify the URL by entering it in your browser. You should see a JSON response with course information similar to the screenshot below.
  <kbd>![setup-clp-step-6](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-clp-step-6.png)</kbd>
  * Add Your Paperform URL: Enter the Paperform URL in the following format: https://api.paperform.co/v1/forms/<name-of-your-form>/fields
    * You created and saved the <name-of-your-form> in Step 6 of [Setup Paperform](https://docs.google.com/document/d/1vyKJlg2J8RaO1CpFdnSAkDhAJqbJXk5Fbdz7UClzZxA/edit#heading=h.hp240bfzrl7w).
    * Example: https://api.paperform.co/v1/forms/c3-template/fields
  * Add Your Paperform Access Token: Enter the Access Token you created and saved in Step 4 of  [Setup Paperform](https://docs.google.com/document/d/1vyKJlg2J8RaO1CpFdnSAkDhAJqbJXk5Fbdz7UClzZxA/edit#heading=h.hp240bfzrl7w).
If you forgot to save the token, you can create a new Access Token and delete the unused one.
<kbd>![setup-clp-step-6-2](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-clp-step-6-2.png)</kbd>
7. After filling in all the required information, click on the “CREATE” button. You will be redirected to a query builder view where the Educators can start building your learning plan by following the [CLP Tool Handbook- Educator Guide](https://docs.google.com/document/d/18Xhye24YIlAHGWjtl9IdIn3HqHXvdE-KifOL0yEhpts/edit).
<kbd>![setup-clp-step-7](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-clp-step-7.png)</kbd>

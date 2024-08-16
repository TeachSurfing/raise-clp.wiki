1. Create a Wordpress instance and install learnpress
2. Create a new course by clicking the "Add New" button. Once you have created a new course, the instructor can begin creating the course structure and content following the guidelines at [Educators Workflow](https://github.com/TeachSurfing/raise-clp/wiki/03:-Educator-Workflow).
<kbd>![setup-wordpress-step-2](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-wordpress-step-2.png)</kbd>

3. Click "Edit" on the course.
4. You will see the “Post ID” in the course URL. Copy the “Post ID” as you will need it when you set up the CLP tool in the next section.
<kbd>![setup-wordpress-step-4](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-wordpress-step-4.png)</kbd>

5. To set up the CLP Tool, you need to install and activate the following plugins:
* Paperform Plugin: 
  * This plugin is required to link and embed your Paperform forms in WordPress.
  * [Download Paperform Plugin](https://wordpress.org/plugins/paperform-form-builder/)
* Redirect Button with User Details:
  * Developed by the Center of Social Innovation Cyprus (CSICY), this plugin integrates with Paperform to include user information in the questionnaire redirect URL.
  * [Download Redirect Button with User Details V.1.0](https://github.com/TeachSurfing/raise-clp/blob/main/wordpress-plugins/redirect_button_user_details.zip)
* LearnPress - Lesson Recommendations:
  * Also developed by CSICY, this plugin integrates with the CLP Tool to store and display the Custom Learning Plan, by marking the optional units of the course for the user.
  * [Download LearnPress - Lesson Recommendations V.4.1.1](https://github.com/TeachSurfing/raise-clp/blob/main/wordpress-plugins/learnpress-lesson-recommendations.zip)

6. Install Astra Theme:
Download and install the [Astra theme](https://wpastra.com/) from the WordPress repository.

7. Install Astra Child Theme:
Download and install the [Astra Child theme](https://github.com/TeachSurfing/raise-clp/blob/main/wordpress-plugins/astra-child.zip) developed by the Center of Social Innovation Cyprus (CSICY). This Child Theme includes a custom code snippet to handle lesson recommendations for users.
The theme is adding the code snippet shown below to the `astra-child\learnpress\loop\single-course\loop-section-item.php` file:
```php
// User Recommendation changes START
global $wpdb;

// Prepare the query to retrieve the lesson recommendations for the current user
$query = $wpdb->prepare(
    "
    SELECT *
    FROM {$wpdb->prefix}learnpress_user_lesson_recommendations
    WHERE user_id = %d AND lesson_id = %d and optional = %d",
    get_current_user_id(), (int)$course_item->get_id(), 1
);

// Execute the query
$queryres = $wpdb->get_results($query);

// if sizeof($queryres) == 1 then the course is optional so the item-optional class will be appended to span.item-name

// User Recommendation changes END
```
Ensure that both the Astra theme and the custom Astra Child Theme are installed and activated to enable the lesson recommendation functionality within the CLP Tool.

8. Create a page named “Questionnaire Demo”
9. Edit the page using the Gutenberg Editor.
10. Add a “Paperform block” by clicking on the plus sign on the top right corner of the page.
<kbd>![setup-wordpress-step-10](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-wordpress-step-10.png)</kbd>

11. In the Form URL field, add the “Customize URL” of your Paperform questionnaire that you configured in the [Step 1: Setup Paperform](https://github.com/TeachSurfing/raise-clp/wiki/02%E2%80%90Step-1:-Setup-Paperform).
<kbd>![setup-wordpress-step-11](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-wordpress-step-11.png)</kbd>

12. Now click on publish. The default path generated for your page is called "questionnaire-demo”. You will need it in the next steps.
13. Go to your course page create a unit called “Create your custom learning plan Demo”
![setup-wordpress-step-13](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-wordpress-step-13.png)</kbd>
14. To add a redirect button to your page, follow these steps:
* Add a Text Block: Go to the page where you want to add the redirect button and insert a text block.
* Include the Shortcode: In the text block, include the following shortcode:
`[redirectto_button pageurl="questionnaire-demo" target="_blank" text="Start Raise Questionnaire"]`
This shortcode, provided by the “Redirect Button with User Details” plugin, creates a button that opens the questionnaire page in a new tab and automatically adds the username, email address, and ID as query parameters required by Paperform.

<kbd>![setup-wordpress-step-14](https://github.com/TeachSurfing/raise-clp/blob/main/wiki-images/setup-wordpress-step-14.png)</kbd>

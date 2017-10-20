This is where you can add and edit any forms used across the site. When you go to a specific form's edit screen, keep in mind it relies HEAVILY on javascript (See js/build.js) You will not be able to edit anything without this file.

# **Left Sidebar**

## **Form Info**

Here, you can input the form title (corresponds to the 'name' column of the [wp_eduglobal_forms](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_forms) db table).

## **Add Field**

Select a field type to insert (See includes/data-arrays.php). Clicking 'Add' saves any current form & field data and adds the new field to the beginning of the form.

## **Options**

Here, you can set a keyword to easily reference the form in shortcodes (so you don't have to know the form_id). This is stored in the 'keyword' column of the [wp_eduglobal_forms](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_forms) db table.

Click the 'Advanced Options' link to toggle more choices such as setting the form method and/or a redirect/message to display upon successful form submission.

**Method** is helpful in determining how the form should be validated and what actions should be performed on form submission.
 ('method' column of the [wp_eduglobal_forms](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_forms) db table.

Example Methods:

* Create User is unique to Register form
* Check Credentials is unique to Login form
* Change User Info can be used on any form that has [fields with a 'store_as' value](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields) such as Change Profile Picture
* Send Email denotes that the form's main purpose is to send an email. You may set the email options when you add a 'button' field to the form (See the fields-dialog.php file description in the [Plugin File Directory](https://github.com/viscfxn/eduglobal-plugin/wiki/Plugin-File-Directory)
* Update Application is unique to the Application Form. It first encrypts and saves any submission data then updates any user info defined within the form
			
**Redirect on Success** refers to what page the user will be redirected to when the form is successfully submitted (no errors). Stored as the page_id ('on_success' column of [wp_eduglobal_forms](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_forms)) Only pages with a parent page of 'User' can be selected.
		
**Message on Success** is a WYSIWYG editor. Click the 3 bars icon next to the label to display all wysiwyg toolbar options
('message' column of [wp_eduglobal_forms](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_forms))
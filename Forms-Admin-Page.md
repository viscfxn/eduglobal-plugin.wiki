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

# **Main Field Edits Section**

## **Toggle Screen Size**

Click the "Toggle Screen Size" text at the top of the main content (just under the [Form Title] Form Fields green title bar).

You will see two rows:
1. List of bootstrap column classes
2. 'min' or 'max'
		
This is crucial to set the bootstrap classes for each field at each screen size. Changing the bootstrap column will change the width of the container which holds all of the fields (directly below). It gives you a fairly accurate preview of each field's size at different screen widths.
		
Changing between 'min' & 'max' will also alter the width depending on the lowest possible and highest possible pixel width of a bootstrap class. This is coordinated through javascript (See js/build.js)
		
You may resize any field (excluding headers & captchas) while a bootstrap col is selected to change its value in the database.

## **Editing Fields**

Hover over a field to see its field type (on the left) and an option to delete the field (trash can on the right)
		
You may also reorder all fields via drag & drop
		
### GREEN FIELDS (excludes header & captcha fields):

Each green field has resize arrows on each end as well as a gear icon on the right side (next to the trash can). Click the gear icon to edit field details.

Field type of 'message' only has a wysiwyg editor and classes input. The rest of these fields have inputs for Label, Required, and Classes. Label displays above the field ('label' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields)). Required  = 'req' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields). Classes is a list of custom classes added to field wrapper upon display. Typically separated with spaces (not commas) and no dots in class name ('classes' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields))
				
You will also see an Advanced Options button for each of these fields EXCEPT for button fields (see button field editing options below.

Click the Advanced Options button to show 3 more inputs: Database Item, Label Note, and Note After Field.
				
**Database Item** - Identifies a field that may be populated by existing user data and changed across db's on form submission ('store_as' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields))

**Label Note/Note After Field** - Clicking the Add/Edit button for either of these will save all form/field data thus far and display a dialog box to determine how the note is displayed (See the fields-dialog.php file description in the [Plugin File Directory](https://github.com/viscfxn/eduglobal-plugin/wiki/Plugin-File-Directory). This is stored as serialized array ('notes' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields)).
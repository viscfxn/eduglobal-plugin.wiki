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
		
### Green Fields in General (excludes header & captcha fields):

Each green field has resize arrows on each end as well as a gear icon on the right side (next to the trash can). Click the gear icon to edit field details.

Field type of 'message' only has a wysiwyg editor and classes input. The rest of these fields have inputs for Label, Required, and Classes. Label displays above the field ('label' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields)). Required  = 'req' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields). Classes is a list of custom classes added to field wrapper upon display. Typically separated with spaces (not commas) and no dots in class name ('classes' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields))
				
You will also see an Advanced Options button for each of these fields EXCEPT for button fields (see button field editing options below.

Click the Advanced Options button to show 3 more inputs: Database Item, Label Note, and Note After Field.
				
**Database Item** - Identifies a field that may be populated by existing user data and changed across db's on form submission ('store_as' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields))

**Label Note/Note After Field** - Clicking the Add/Edit button for either of these will save all form/field data thus far and display a dialog box to determine how the note is displayed (See the fields-dialog.php file description in the [Plugin File Directory](https://github.com/viscfxn/eduglobal-plugin/wiki/Plugin-File-Directory). This is stored as serialized array ('notes' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields)).

### Editing a Text field

Text fields only have the inputs/settings mentioned above.

### Editing a Textarea field

Textarea fields only have the inputs/settings mentioned above. The default number of rows is 8 but you can likely change this by adding a custom class (again, see 'classes' above)

### Editing a Date field

Date fields only have the inputs/settings mentioned above.
		
The date range used for a date field is automatically determined by its 'store_as' value AKA 'Database Item' input (See js/forms.js to see how the datepickers are initialized)

For Example:
			
If the Database Item = Birthday, the date range will be from the current date to 100 years ago (ex: if it is 2025, the date range will be set as 1925 - 2025) (excessive, I know. w/e)

If the Database Item = any of the following, the date range will only be a 3 year span with the middle/default year being the current application year (ex: if it's the 2025 Application, the selectable dates will be 2024 - 2026)

* Availability Start Date
* Availability End Date
* Internship Start Date
* Internship End Date
			
If the Database Item = anything else (including 'none'), the date range will be considered 'general' which goes from 8 years prior to the current date up to 20 years past the current date (ex: if it is 2025, the date range will be set as 2017 - 2045).

Again, this is determined in javascript when datepicker is initialized so see js/forms.js to make changes to these date ranges.

### Editing a Message field

Message fields only has a wysiwyg editor and classes input. This field just prints a message within the form; it has no inputs. If you want the user to INPUT a message, use a textarea field instead (see above).

### Editing a File Upload field

File upload fields have two additional options within the Advanced Options section.

**1. File type - Document or Photo**

* Document restricts upload to .pdf, .doc, or .docx
* Photo restricts upload to .jpg, .png, or .gif

If you want to add a possible document type, you will need to add it in the fields-content.php file and update the validation functions in functions/form-validation.php and action functions in functions/form-actions.php (See the [Plugin File Directory](https://github.com/viscfxn/eduglobal-plugin/wiki/Plugin-File-Directory).
				
**2. Directory - Eduglobal Main, User Images, or User Essays**

* Eduglobal Main = wp_content/eduglobal/file.extension
* User Images = wp_content/eduglobal/user_imgs/file.extension
* User Essays = wp_content/eduglobal/user_essays/file.extension

### Editing a Header field

The blue header field technically does have a 'label' input that is simply the header text to be printed in <h2> tags within a field wrapper that always spans the full form width (all bootstrap col- classes are set to 12). Hover over a header bar to see/edit the header text.

### Editing a Button field

Button fields have a single input of Button Click Action instead of the Advanced Options toggle button. Similar to the Label Note/Note After Field options, clicking the Edit button under Button Click Action will save all form/field data thus far and display a dialog box to determine what function the button performs. This is crucial, as it is cross-referenced with the form method to determine additional functions to be performed on form submission (See fields-dialog.php and validate.php in the [Plugin File Directory](https://github.com/viscfxn/eduglobal-plugin/wiki/Plugin-File-Directory).
		
The Button Click Action details are stored as a serialized array ('data' column of [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields)).

### Editing a Dropdown, Checkbox, or Radio field

Let's call these 'Select Options' fields. They have the same settings in this form edit screen but are displayed in a form as their corresponding type.
		
'Select Options' fields have additional options within the Advanced Options section.
		
**Populate From**

Choose an existing list of data defined elsewhere in the site such as Universities, Clinical Sites, etc. You can also choose Manual Input to set custom values.

Upon setting 'Populate From' to Manual Input, you will see a row or series of rows wherein you may set an option's label and value. Click 'Add Option' to add additional options (at the bottom of the list) or click the red minus sign that appears when hovering over a row to delete an option. This heavily relies on javascript in js/build.js.
			
For Dropdown fields only, the list of choices (whether dynamically or manually inputted) is preceded by an option labeled '[Select]' without a value set when displayed on the front end.
		
For Checkbox fields only, if the Populate From value is set to Clinical	Settings or Clinical Emphases, the 'Any' option will be used to toggle	all checkboxes within that field on and off.

Checkbox and radio fields are printed horizontally. (See display.php in the [Plugin File Directory](https://github.com/viscfxn/eduglobal-plugin/wiki/Plugin-File-Directory)
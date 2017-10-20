Here's a breakdown of the plugin files, basically the purpose of each and where they are used. There are more specific comments within the code in each file but this should give you the gist of how it all fits together. You can access the files via SFTP in the WPEngine dashboard.

## Root plugin folder

#### **`admin.php`**

This initializes the plugin, including (but not limited to) the following:

* Establishes the backend admin pages for Applications, Confirmed Interns, Excel Download, and Forms.
* Adds custom buttons to WYSIWYG editors for easy access to the brand colors (#3c4c74 - navy, #4489b0 - light blue, #48b46c - green) as well as the option to add user-specific variables.
* Creates file upload directories for user photos and essays.
* Establishes the necessary [database tables](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/)
* Adds shortcodes
* Initializes Dompdf (pdf download generator) and PHPExcel (excel download generator)

#### **`build.php`**

This is used on the Forms page. By itself, it displays the table of all forms with their Edit links. Once a form Edit link is clicked, the files fields-content.php, fields-dialog.php, and fields-process.php are used to incorporate all individual form editing options.

#### **`display.php`**

This contains the main function that is used to display a given form on the front end. It pulls data from the [wp_eduglobal_forms]((https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_forms) and [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields) tables to determine which fields to display, in which order, with which properties, etc. It also checks for existing data to autofill based on which user/application is being displayed.

#### **`excel-export.php`**

This contains the necessary steps to correctly create and format an Excel document containing the applicant info specified on the Excel Download page (see interns-export.php)

#### **`fields-content.php`**

This populates a single form's edit page by pulling the form's field data from [wp_eduglobal_fields](https://github.com/viscfxn/eduglobal-plugin/wiki/Database-Tables/#wp_eduglobal_fields).

#### **`fields-dialog.php`**

This displays dialog boxes containing additional info for fields that need a note within their label or a note following the field. For example, the Change Email form displays the text "Unconfirmed" next to the label on the email field when users, you guessed it, haven't confirmed their email. It also displays a 'Resend Confirmation Email' link after the field. To get a better idea of how these work, click on the Add/Edit Label Note or Add/Edit Note After Field buttons within a field's options.

The fields dialog box is also used for button fields to specify special actions to take upon clicking a button. You can see how this works by clicking the Edit Button Click Action link within a button field's options.

#### **`fields-process.php`**

This saves the form and field data in the database when you click Save Form, Add Field, or launch a dialog box.

#### **`functions.php`**

This contains the core functions used frequently across the plugin. The most important ones are described on the [Functions wiki page](https://github.com/viscfxn/eduglobal-plugin/wiki/Functions) and there are also comments within the file itself to explain the purpose of other miscellaneous functions.

This file also declares a bunch of global variables used across the plugin. See the actual file for comments on these.

#### **`interns-export.php`**

This displays the Excel Download page that allows you to select options/preferences for the Excel document you wish to output. The actual file is created in excel-export.php using the PHPExcel library within the includes folder.

#### **`pdf.php`**

This is a pretty basic HTML output of a user's application that is used to generate a PDF download via the Dompdf library within the includes folder.

#### **`submission.php`**

This displays a single user application on the back end along with the applicant's photo and name. There is a dropdown to download the application as a pdf, download the essay, and download their photo (given that all of these items have been submitted).

#### **`table-actions.php`**

This displays a dialog box similar to that of the fields-dialog.php file. It is used for the main Applications and Confirmed Interns pages/tables. It is primarily used with the mass actions dropdown. It grabs the checkmarked applicants and allows you to add additional info and confirm or cancel the actions. For example, it displays the date inputs when you select the "Change Internship Dates" action or a simple Confirm/Cancel message when you select the "Approve Applications" action.

This file is also used with build.php for when you'd like to delete a form (again, a confirm/cancel dialog box).

#### **`validate.php`**

This takes posted form data (on the frontend) and checks for errors, saves the data, and performs actions where applicable. The specific validation functions are defined in the form-validation.php file and the data saving functions are defined in the form-actions.php file (both are in the functions folder).
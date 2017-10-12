All data relating to forms on the site as well as applicant/internship information is stored in the following tables:

**[wp_eduglobal_forms](#wp_eduglobal_forms)**

**[wp_eduglobal_fields](#wp_eduglobal_fields)**

**[wp_eduglobal_users](#wp_eduglobal_users)**

**[wp_eduglobal_subs](#wp_eduglobal_subs)**

**[wp_eduglobal_interns](#wp_eduglobal_interns)**

# **wp_eduglobal_forms**

This table stores general data for forms.

## Columns:

#### **`id`**

(integer) - Identifies each unique form. Auto-increments.

#### **`name`**

(varchar)(255) - Form title.

#### **`is_special`**

(varchar)(15) - This can be used to identify key forms in case the form_id or keyword changes. You must set this manually and it must be unique. Right now, the Internship Application has an 'is_special' value of 'is_app'. The sidebar shown in the back end when viewing an applicant's submission has an 'is_special' value of 'is_sidebar'.

#### **`keyword`**

(varchar)(255) - This is used to make forms easier to identify, particularly in shortcodes.

#### **`method`**

(varchar)(10) - The method refers to how the form should be processed. Each method may have different validation rules and actions to be performed on form submission.

#### **`on_success`**

(integer)(11)	- The page id to redirect to upon successful form submission (no errors).

#### **`message`**

(longtext) - Optional WYSIWYG message to display on form submission.

# **wp_eduglobal_fields**

This table stores all fields data for eduglobal forms.

## Columns:

#### **`id`**

(integer) - Identifies each unique field. Auto-increments.

#### **`form_id`**

(integer) - Identifies which form the field belongs to.

#### **`order`**

(integer) - Indicates the order in which the field appears within the form.

#### **`label`**

(varchar)(255) - The field label, printed above the field input.

#### **`req`**

(varchar)(10) - Text value of 'true' or 'false' indicating whether the field is required or not 

#### **`type`**

(varchar)(20) - The field type.

#### **`classes`**

(varchar)(1200) - Custom classes to add to the field's wrapper when displayed in its form.

#### **`store_as`**

(varchar)(120) - Identifies the field as containing important info relating to the database.

#### **`bootstrap`**

(longtext) - A serialized array of bootstrap 'col-' classes to be applied to the field's wrapper when displayed in its form.				

#### **`data`**

(longtext) - A serialized array of any additional data for the field. Typically used to store info about a button field, mainly what action(s) should be taken upon clicking the button.
 
#### **`notes`**

(longtext) - A serialized array of data that store information about notes a field may have within its label or after the field input.

# **wp_eduglobal_users**

This table stores data about users with the role of 'applicant'. It basically complements the native **wp_users** table and provides quick access to frequently referenced applicant information.

## Columns:
 
#### **`user_id`**

(integer)(11) - This is set immediately after the user is created in the native **wp_users** table.
 
#### **`first_name`**

(varchar)(255) - Applicant's first name.
 
#### **`last_name`**

(varchar)(255) - Applicant's last name.
 
#### **`email`**

(varchar)(255) - Applicant's email address.
 
#### **`university`**

(varchar)(255) - Applicant's university.
 
#### **`confirm`**

(varchar)(20) - This refers to whether or not the user has completed the 'confirm' task (i.e. whether or not their email addresshas been confirmed).
 
#### **`cookie`**

(varchar)(35) - Unique cookie that determines if the link clicked in a "Confirm Email" email is valid. Consists of a randomly generated alphanumeric string of 6 characters appended by '&sent=' and the datetime value for when the email was sent.
 
#### **`pw_reset`**

(varchar)(35) - Unique cookie that determines if the link clicked in a "Reset Password" email is valid. Consists of a randomly generated alphanumeric string of 6 characters appended by '&sent=' and the datetime value for when the email was sent.
 
#### **`photo`**

(varchar)(1200) - File url of an applicant's photo.

# **wp_eduglobal_subs**

This table stores data for submissions of the Internship Application form.

Currently, there's no need to store data for submissions of other forms since they are only designed to send emails or update values in the existing database tables. If you want to store submissions of other forms in the database, you should make a separate table that at least has columns for the form_id and submission data.

## Columns:
 
#### **`sub_id`**

(integer)(11) - Identifies each unique application. Auto-increments.
 
#### **`year`**

(year)(4) - Application year.
 
#### **`date`**

(datetime) - When the application was submitted.
 
#### **`user_id`**

(intger)(11) - Ties the application to a user.
 
#### **`application`**

(varchar)(255) - This refers to user's status in regards to the 'application' task (i.e. whether the application is submitted, pending approval, approved, denied, etc).
 
#### **`pref_setting`**

(varchar)(255) - Preferred clinical setting indicated in the application. This is also stored within the 'data' column.
 
#### **`pref_emphasis`**

(varchar)(255) - Preferred clinical emphasis indicated in the application. This is also stored within the 'data' column.
 
#### **`avail_start`**

(date) - Availability start date indicated in the application. This is also stored within the 'data' column.
 
#### **`avail_end`**

(date) - Availability end date indicated in the application. This is also stored within the 'data' column.
 
#### **`data`**

(longtext) - A serialized array of encrypted values for each field of the application (excluding the essay, which is in its own column). When decrypted and unserialized, the array is structured as field_id => inputted value.
 
#### **`essay`**

(varchar)(1200) - File url of an applicant's essay.

# **wp_eduglobal_interns**

This table stores data about internships assigned based on application submissions. It basically extends the [wp_eduglobal_subs](#wp_eduglobal_subs) table.

## Columns:
 
#### **`sub_id`**

(integer)(11) - Ties the internship information to an application.
 
#### **`user_id`**

(integer)(11) - Ties the internship information to a user.
 
#### **`year`**

(year)(4) - Internship application year.
 
#### **`loc_id`**

(integer)(11) - Identifies which clinical site (AKA location) an intern is assigned to. This comes from the id of each post with the custom post type 'locations'.
 
#### **`start_date`**

(date) - Assigned start date of the internship.
 
#### **`end_date`**

(date) - Assigned end date of the internship.
 
#### **`weeks`**

(integer)(11) - Assigned number of weeks for the internship.
 
#### **`emphasis`**

(varchar)(255) - Assigned clinical emphasis for the internship
 
#### **`is_paid`**

(varchar)(20) - This refers to user's status in regards to the 'is_paid' task (i.e. whether the administrative fee deposit has been paid or not).
 
#### **`codice`**

(varchar)(255) - An encrypted value of an intern's 'codice fiscale' (Italian fiscal code). This is a tax code that students must obtain prior to their internship.
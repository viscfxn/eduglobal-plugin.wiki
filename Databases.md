`wp_eduglobal_fields`
This table stores all fields data for eduglobal forms.
It has the following columns:
`id`
(integer) - Identifies each unique field. Auto-increments.

`form_id`
(integer) - Identifies which form the field belongs to.

`order`
(integer) - Indicates the order in which the field appears within the form.

`label`
varchar(255) - The field label, printed above the field input.

`req`
varchar(10) - Text value of 'true' or 'false' indicating whether the field is required or not 

`type`
varchar(20) - The field type.

`classes`
varchar(1200) - Custom classes to add to the field's wrapper when displayed in its form.

`store_as`
varchar(120) - Identifies the field as containing important info relating to the database.

`bootstrap`
longtext - A serialized array of bootstrap 'col-' classes to be applied to the field's wrapper when displayed in its form.				

`data`
longtext - Additional miscellaneous data for the field. Typically 
	notes			longtext				: can add a note within the field label or after the field input

wp_eduglobal_forms
	id				int(11) auto increment	: identifies each unique form
	name			varchar(255)			: form title
	is_special		varchar(15)				: used to identify key forms in case the form id or keyword changes (ex: is_app)
	keyword			varchar(255)			: used to make shortcodes easier to write/identify
	method			varchar(10)				: how the form should be processed (ex: creating a user vs changing a user, etc)
	on_success		int(11)					: page id to redirect to upon succesful form submission (no errors)
	message			longtext				: optional wysiwyg message to display on form submission

wp_eduglobal_users
	user_id			int(11)					: set immediately after the user is created in the native wp_users database
	first_name		varchar(255)
	last_name		varchar(255)
	email			varchar(255)
	university		varchar(255)
	confirm			varchar(20)				: whether or not email has been confirmed
	cookie			varchar(35)				: unique cookie that determines if the confirmation email link clicked is valid
	pw_reset		varchar(35)				: unique cookie that determines if the password reset email link clicked is valid
	photo			varchar(1200)			: url of user photo

wp_eduglobal_subs
	sub_id			int(11) auto increment	: identifies unique application submission
	year			year(4)					: identifies year of application submission
	date			datetime				: date when the application was submitted
	user_id			int(11)					: ties the submission to a user
	application		varchar(255)			: status of application
	pref_setting	varchar(255)			: preferred clinical setting indicated in the application
	pref_emphasis	varchar(255)			: preferred clinical emphasis indicated in the application
	avail_start		date					: availability start date indicated in the application
	avail_end		date					: availability end date indicated in the application
	data			longtext				: encrypted array of submission values index by field id => inputted value
	essay			varchar(1200)			: url of submission essay

wp_eduglobal_interns
	sub_id			int(11)					: ties the intern info to a specific submission
	user_id			int(11)					: ties the intern info to a specific user
	year			year(4)					: ties the intern info to a specific submission
	loc_id			int(11)					: reflects the year of application submission
	start_date		date					: assigned start date of internship
	end_date		date					: assigned end date of internship
	weeks			int(11)					: assigned number of weeks for internship
	emphasis		varchar(255)			: assigned clinical emphasis for internship
	is_paid			varchar(20)				: status of deposit (paid or unpaid)
	codice			varchar(255)			: codice fiscale - italian identification that students must apply for
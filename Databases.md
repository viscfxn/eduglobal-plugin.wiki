# wp_eduglobal_fields

This table stores all fields data for eduglobal forms.

## Columns:

**`id`**

(integer) - Identifies each unique field. Auto-increments.

**`form_id`**

(integer) - Identifies which form the field belongs to.

**`order`**

(integer) - Indicates the order in which the field appears within the form.

**`label`**

varchar(255) - The field label, printed above the field input.

**`req`**

varchar(10) - Text value of 'true' or 'false' indicating whether the field is required or not 

**`type`**

varchar(20) - The field type.

**`classes`**

varchar(1200) - Custom classes to add to the field's wrapper when displayed in its form.

**`store_as`**

varchar(120) - Identifies the field as containing important info relating to the database.

**`bootstrap`**

longtext - A serialized array of bootstrap 'col-' classes to be applied to the field's wrapper when displayed in its form.				

**`data`**

longtext - Additional miscellaneous data for the field. Typically
 
**`notes`**

longtext - can add a note within the field label or after the field input
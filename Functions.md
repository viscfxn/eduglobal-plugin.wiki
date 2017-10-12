# **get_eduglobal_db**

## Usage

`<?php unserialize(get_eduglobal_db($edu_db,$sort_by,$logic,$conditions,$return_db,$index_by,$formats)); ?>`

## Parameters

#### **`$edu_db`**

(string)(required) - Shorthand name of the eduglobal database table (table name without the 'wp_eduglobal_' prefix). Can be 'forms', 'fields', 'subs', 'users', or 'interns'. Default: none

#### **`$sort_by`**

(string/array)(optional) - Name of the column within the $edu_db table that you would like to sort the results by. Sorting occurs in ascending order by default so to sort in descending order, use an array structured as: array('column_name','DESC'). Default: 'primary'

#### **`$logic`**

(string)(optional) - This variable is used in conjunction with the $conditions parameter to filter the returned data. Can be 'and', 'or', or 'and_or'. Use 'and' to only return data that matches all of the rules listed in $conditions. Use 'or' to return data that matches at least one of the rules listed in $conditions. Use 'and_or' to return data that matches all rules in the 'and' array in $conditions and matches at least one of the rules in the 'or' array in $conditions. For filtering to work, both $logic and $conditions have to be set. Default: 'none'

#### **`$conditions`**

(array)(optional) - This variable is used in conjunction with the $logic parameter to filter the returned data. It is a multidimensional array that indicates what rule(s) the data must fit to be returned. If $logic is set to 'and' or 'or', the main indices are one or both of the following: 'is' and 'is_not'. Each index must point to a sub-array that is indexed by the column name(s) used to match values. Finally, each column name index points to either a string or array that indicates which values pass the rule. 

Can be 'and', 'or', or 'and_or'. Use 'and' to only return data that matches all of the rules listed in $conditions. Use 'or' to return data that matches at least one of the rules listed in $conditions. Use 'and_or' to return data that matches all rules in the 'and' array in $conditions and matches at least one of the rules in the 'or' array in $conditions. For filtering to work, both $logic and $conditions have to be set. Default: 'none'
# **get_eduglobal_db**

## Usage

````
<?php

$data = get_eduglobal_db($edu_db,$sort_by,$logic,$conditions,$return_db,$index_by,$formats);

if($data){
	unserialize($data);
}

?>
````

## Parameters

#### **`$edu_db`**

(string)(required) - Shorthand name of the eduglobal database table. Can be 'forms', 'fields', 'subs', 'users', or 'interns'. Default: none

#### **`$sort_by`**

(string/array)(optional) - Name of the table column to sort the results by in ascending order. To sort in descending order, use an array structured as: array('column_name','DESC'). Default: 'primary'

#### **`$logic`**

(string)(optional) - This parameter is used in conjunction with the $conditions parameter to filter the returned data. Can be 'and', 'or', or 'and_or'. Use 'and' to only return data that matches all of the rules listed in $conditions. Use 'or' to return data that matches at least one of the rules listed in $conditions. Use 'and_or' to return data that matches all rules in the 'and' array in $conditions and matches at least one of the rules in the 'or' array in $conditions. For filtering to work, both $logic and $conditions have to be set. Default: 'none'

#### **`$conditions`**

(array)(optional) - This parameter is used in conjunction with the $logic parameter to filter the returned data. It is a multidimensional array that indicates what rule(s) the data must fit to be returned. If $logic is set to 'and' or 'or', the main indices are one or both of the following: 'is' and 'is_not'. Each index must point to a sub-array that is indexed by the column name(s) used to match values. Finally, each column name index points to either a string or array that indicates which values pass the rule. Default: 'none'

#### **`$index_by`**

(string)(optional) - Determines what the returned array will be indexed by. You can use the name of any column in the table to return an associative array or 'int' to return	a numeric array. Default 'int'

#### **`$formats`**

(array/boolean)(optional) - Determines how certain data is printed. (ex: dates in the database are stored as YYYY-MM-DD but printed as m/d/yy or d/m/yy if the desired result is European formatting). Default: false

## Returns

A serialized array of data or false if no matching data exists.

## Examples in Retrieving User Data

For these examples, let's pretend the **wp_eduglobal_users** and **wp_eduglobal_subs** tables have the following values:

### wp_eduglobal_users

<table>
	<thead>
		<tr>
			<td>user_id</td>
			<td>first_name</td>
			<td>last_name</td>
			<td>email</td>
			<td>university</td>
			<td>confirm</td>
			<td>cookie</td>
			<td>pw_reset</td>
			<td>photo</td>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>1</td>
			<td>Bruce</td>
			<td>Wayne</td>
			<td>bwayne@gotham.edu</td>
			<td>Gotham University</td>
			<td>complete</td>
			<td></td>
			<td></td>
			<td>http://eduglobalassociates.org/wp-content/uploads/eduglobal/user_imgs/Wayne_ID1.jpg</td>
		</tr>
		<tr>
			<td>2</td>
			<td>Ellen</td>
			<td>Degeneres</td>
			<td>ellen@uno.edu</td>
			<td>University of New Orleans</td>
			<td>complete</td>
			<td></td>
			<td></td>
			<td>http://eduglobalassociates.org/wp-content/uploads/eduglobal/user_imgs/Degeneres_ID2.gif</td>
		</tr>
		<tr>
			<td>3</td>
			<td>Gregory</td>
			<td>House</td>
			<td>ghouse@jhu.edu</td>
			<td>Johns Hopkins University</td>
			<td>complete</td>
			<td></td>
			<td></td>
			<td>http://eduglobalassociates.org/wp-content/uploads/eduglobal/user_imgs/House_ID3.jpg</td>
		</tr>
		<tr>
			<td>4</td>
			<td>Harvey</td>
			<td>Dent</td>
			<td>whiteknight@gotham.edu</td>
			<td>Gotham University</td>
			<td>incomplete</td>
			<td>2fACeD&sent=2008-06-18 02:32:00</td>
			<td></td>
			<td>http://eduglobalassociates.org/wp-content/uploads/eduglobal/user_imgs/Dent_ID4.png</td>
		</tr>
		<tr>
			<td>5</td>
			<td>Eric</td>
			<td>Foreman</td>
			<td>eforeman@jhu.edu</td>
			<td>Johns Hopkins University</td>
			<td>complete</td>
			<td></td>
			<td></td>
			<td>http://eduglobalassociates.org/wp-content/uploads/eduglobal/user_imgs/Foreman_ID5.jpg</td>
		</tr>
	</tbody>
</table>

### wp_eduglobal_subs

<table>
	<thead>
		<tr>
			<td>sub_id</td>
			<td>year</td>
			<td>date</td>
			<td>user_id</td>
			<td>application</td>
			<td>pref_setting</td>
			<td>pref_emphasis</td>
			<td>avail_start</td>
			<td>avail_end</td>
			<td>data</td>
			<td>essay</td>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>1</td>
			<td>2020</td>
			<td>2018-08-01 11:16:04</td>
			<td>5</td>
			<td>complete</td>
			<td>Any</td>
			<td>Neuro</td>
			<td>2020-01-01</td>
			<td>2020-12-31</td>
			<td>a:30:{i:61;s:91:"enx2:eNcRypT3D+d8A...";}</td>
			<td>http://eduglobalassociates.org/wp-content/uploads/eduglobal/user_essays/Foreman_ID5_2020_Essay.docx</td>
		</tr>
		<tr>
			<td>2</td>
			<td>2020</td>
			<td>2018-10-31 12:22:53</td>
			<td>1</td>
			<td>complete</td>
			<td>Rehab, Outpatient</td>
			<td>Cardio-Pulm</td>
			<td>2020-03-13</td>
			<td>2020-06-20</td>
			<td>a:30:{i:61;s:91:"enx2:eNcRypT3D+d8A...";}</td>
			<td>http://eduglobalassociates.org/wp-content/uploads/eduglobal/user_essays/Wayne_ID1_2020_Essay.pdf</td>
		</tr>
		<tr>
			<td>3</td>
			<td>2020</td>
			<td>2019-02-14 12:27:35</td>
			<td>4</td>
			<td>inactive</td>
			<td>Any</td>
			<td>Cardio-Pulm</td>
			<td>2020-03-17</td>
			<td>2020-10-04</td>
			<td>a:30:{i:61;s:91:"enx2:eNcRypT3D+d8A...";}</td>
			<td>http://eduglobalassociates.org/wp-content/uploads/eduglobal/user_essays/Dent_ID4_2020_Essay.docx</td>
		</tr>
		<tr>
			<td>4</td>
			<td>2020</td>
			<td>2019-04-01 13:55:36</td>
			<td>2</td>
			<td>complete</td>
			<td>Any</td>
			<td>Any</td>
			<td>2020-01-26</td>
			<td>2020-09-08</td>
			<td>a:30:{i:61;s:91:"enx2:eNcRypT3D+d8A...";}</td>
			<td>http://eduglobalassociates.org/wp-content/uploads/eduglobal/user_essays/Degeneres_ID2_2020_Essay.pdf</td>
		</tr>
		<tr>
			<td>5</td>
			<td>2020</td>
			<td>2019-06-05 23:59:59</td>
			<td>3</td>
			<td>complete</td>
			<td>Rehab</td>
			<td>Ortho</td>
			<td>2020-04-27</td>
			<td>2020-12-25</td>
			<td>a:30:{i:61;s:91:"enx2:eNcRypT3D+d8A...";}</td>
			<td>http://eduglobalassociates.org/wp-content/uploads/eduglobal/user_essays/House_ID3_2020_Essay.doc</td>
		</tr>
	</tbody>
</table>
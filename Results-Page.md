# How does the results page work?
![Results-Page-Image](https://i.imgur.com/eQSL6sU.png)  
The results page is a page that is generated for each sample, during its processing.  
This page allows doctors to view and label their patients results via an easy to use GUI.  

* ### Displaying the results
	The results are displayed simply by showing the images from the current folder,  
	Preferably in some tabbed layout:  
	```html
	<div class="content-wrap">
		<section id="section-bar-1"><img src="%%%FILE_NAME_FULL%%%_dia.png" alt="Final Image" style="height:550px;"></section>
		<section id="section-bar-2"><img src="%%%FILE_NAME_FULL%%%_pre.png" alt="Processed Image" style="height:550px;"></section>
		<section id="section-bar-3"><img src="%%%FILE_NAME_FULL%%%_raw.png" alt="Raw Image" style="height:300px;"></section>
	</div>
	```
	Explanation about the %%% Keys, will be given at the "Results template" section.   
<br />

* ### Labeling interface
	![Result-label-list](https://i.imgur.com/QcSPpiL.png)  
   
	In order to let the doctors label the results, a special link will be mailed to them, if the user who uploaded the sample mentioned them as their doctor. The link will contain a GET parameter in the URL named id_DOC, which will be then hashed by md5 and compared to the hash stored in the results page.  
	The php script checks if it is the correct doctor, if so, it checks if another GET parameter (new label, sent when selecting an item from the list) is set, and if it is, changes the content of the label text file.
	```php
	<?php
	$doc_ID = $_GET['doc_ID'];
	if(md5($doc_ID) == "ec96e39ddb6f2fb6e33b33744c84beab") { // If Correct doctor
		$classes = array(
			'c_none' => 'None',
			'c_healthy' => 'Healthy',
			'c_pvd_a' => 'PVD Class A',
			'c_pvd_b' => 'PVD Class B',
			'c_pvd_c' => 'PVD Class C',
			'c_undiagnosable' => 'Undiagnosable',
		);
		// If new classification was submitted:
		$new_Class = $_GET['new_Class'];
		if($new_Class) {
			// Update file here
			$c_file = fopen("%%%DIAGNOSE_FILE_NAME%%%", "w") or die("Unable to open file!");
			$txt = $classes[$new_Class];
			fwrite($c_file, $txt);
			fclose($c_file);
			$isUpdated = "TRUE";
		}
		// Print welcome data, read current classification from file
		echo "Welcome, %%%DOC_NAME%%% <br />";
		$curr_txt = file_get_contents('%%%DIAGNOSE_FILE_NAME%%%');
		// Setup selection box (Loops through classes array)
		echo "Classification:   ";
		echo "<select id=\"classification\" onchange=\"updateText()\">";
		foreach( $classes as $cid => $ctxt)
			if($curr_txt == $ctxt)
				echo "<option value=\"$cid\" selected>$ctxt</option>";
			else
				echo "<option value=\"$cid\">$ctxt</option>";
		echo "</select>";
		// Set updated text:
		if($isUpdated == "TRUE") {
			echo "<b id=\"saved_txt\"> <font color=\"green\">  ✓ (saved) </font></b>";
		}
	}
	?>
	```  
	  
	  
	Some helper javascript functions:
	```javascript
	 setInterval(emptySavedText, 3000);
	function updateText() {
		var x = document.getElementById("classification").value;
		window.location.href = "?doc_ID="+ findGetParameter("doc_ID") +"&new_Class=" + x;
	}
	function emptySavedText() {
		document.getElementById("saved_txt").innerHTML = "";
	}
	function findGetParameter(parameterName) {
		var result = null,
			tmp = [];
		var items = location.search.substr(1).split("&");
		for (var index = 0; index < items.length; index++) {
			tmp = items[index].split("=");
			if (tmp[0] === parameterName) result = decodeURIComponent(tmp[1]);
		}
		return result;
	}
	```
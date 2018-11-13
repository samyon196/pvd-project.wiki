# How index page works?
![Image-of-index](https://i.imgur.com/9XjCvT8.png)

```php
<?php
	// List all the files, according to the RegEx.
	$Directory 	= new RecursiveDirectoryIterator('./Samples_Processed');
	$Iterator 	= new RecursiveIteratorIterator($Directory);
	$Files 		= new RegexIterator($Iterator, '/^.+(.html)$/i', RecursiveRegexIterator::GET_MATCH);
	
	// File associative-array is ordered by date, oldest first. reverse the order.
	$Filenames_Sorted = array();
	foreach($Files as $Name => $FileStruct)
		array_push($Filenames_Sorted, $Name);
	$Filenames_Sorted = array_reverse($Filenames_Sorted);
	
	// Output buttons for each sample file.
	foreach($Filenames_Sorted as $Name)
	{
		$Img = rtrim($Name, ".html");
		$Img = $Img . "_dia.png";
		$Tokens = explode("_", $Name);
		$Year = explode(".", end($Tokens))[0];
		echo "<div class=\"SampleCard\" onclick=\"location.href='$Name'\"><img src=\"$Img\"><div class=\"SampleCardTxt\"><span>$Tokens[2]</span><br>$Tokens[6]:$Tokens[7]:$Tokens[8]<br>$Tokens[3], $Tokens[4] $Tokens[5], $Year</div></div>";
	}

	// Pad the grid with empty buttons!
	$Columns=3;
	$AddRows=3;
	$NumButtons=count($Filenames_Sorted);
	$AddButtons=$Columns-$NumButtons%$Columns;
	for($x=0; $x<($AddButtons+$Columns*$AddRows); $x++) {
		echo "<div class=\"SampleCard\"><img src=\"im.png\"><div class=\"SampleCardTxt\"><span>.</span><br>.<br>.</div></div>";
	}
?>
```
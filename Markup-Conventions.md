**General page structure** *(todo: classes will move to data- attributes)* :

All pages in jQuery Mobile start with an HTML5 doctype. In the head, references to jQuery, jQuery Mobile and the mobile theme CSS are all required:

	<!DOCTYPE html> 
	<html> 
		<head> 
			<title>Page Title</title> 
			<link rel="stylesheet" type="text/css" href="..." /> 
			<script type="text/javascript" src="jquery-min.js"></script>
			<script type="text/javascript" src="jquery-mobile-min.js"></script>
		</head> 
		<body> 
          ...
		</body>
	</html>


Inside the body tag, each view or "page" on the mobile device is identified with a div with a data-role of of page:

	<div data-role="page">
		...
	</div>

A page typically has 3 regions: a top header bar, content area and bottom footer bar. Each of these is identified with a semantic data-role.

	<div data-role="page">
		<div data-role="header">...</div>
		<div data-role="content">...</div>
		<div data-role="footer">...</div>
	</div>


	<div data-role="page">
		<div data-role="header">
			<h1>Page Title</h1>
			<a href="index.html" class="ui-back" data-icon="arrow-l">Home</a>
		</div>
		<div data-role="content">
			...
		</div>
		<div data-role="footer">
			...
		</div>
	</div>
A single HTML document can contain either a single 'page' or, by stacking multiple divs with a data-role of of "page", multiple 'pages' can be assembled and loaded together. This allows you to build a small site of application within a single document and jQuery Mobile will simply display the first 'page' it finds in the source order when the page loads. 

<!-- I'm the first page and will be displayed onLoad -->
<div data-role="page">
...
</div>

<!-- I'm the second page and will be shown only if linked to -->
<div data-role="page">
...
</div>


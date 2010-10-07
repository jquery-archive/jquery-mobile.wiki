**General page structure** *(todo: classes will move to data- attributes)* :

To create a 

In jQuery Mobile, each view or "page" is identified with a div with a data-role of of page:

<div data-role="page">
...
</div>

You can have multiple pages inside a single HTML document as a series of stacked divs, each with a data-role of of page. This allows you to build a small site of application with a single document. jQuery Mobile will display the first 'page' it finds in the source order.

	<!DOCTYPE html> 
	<html> 
		<head> 
			<title>Page Title</title> 
			<link rel="stylesheet" type="text/css" href="..." /> 
			<script type="text/javascript" src="..."></script>
		</head> 
		<body> 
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
		</body>
	</html>
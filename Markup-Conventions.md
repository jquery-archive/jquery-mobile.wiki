**General page structure** *(todo: classes will move to data- attributes)* :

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
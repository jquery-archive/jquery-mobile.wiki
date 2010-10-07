**General page structure**

All pages in jQuery Mobile are built with clean, semantic HTML to ensure broad compatibility with pretty much any web-enabled device. In devices that interpret CSS and JavaScript, jQuery Mobile applies progressive enhancement techniques to unobtrusively transform the page into a rich, interactive experience that leverages the power of jQuery and CSS3. This framework is designed to be very fast and easy to use so designers and developers can build complex mobile-optimized web apps and sites with little or no JavaScript knowledge but powerful and extensible enough to work for experienced developers to build highly customized experiences.

The jQuery Mobile library uses a ```mobilize()``` function that automatically initializes the mobile plugins for all the widgets found on a page. Custom HTML5 ```data``` attributes in HTML markup are used to identify the role of the code and act as the trigger for the mobilize function. For example, a ```data-role="listview"``` attribute on an unordered list tells the mobilize function to apply all the CSS classes and JavaScript behaviors required to transform a simple list of links into a finger-friendly mobile list view widget. Developers can choose to omit the ```mobilize()``` function and write their own tools to trigger the jQuery Mobile plugins, but it is a convenient way to unobtrusively apply the plugins in consistent way.

Following HTML markup conventions are essential to this approach because markup is the primary mechanism we use to configure the mobile experience in jQuery Mobile. Validate your code and always avoid the use of inline styles or JavaScript event handlers to ensure the best results. 

A jQuery Mobile site starts with an HTML5 'doctype'. In the 'head', references to jQuery, jQuery Mobile and the mobile theme CSS are all required to start things off:

```html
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
```

**Pages** 

Inside the ```<body>``` tag, each view or "page" on the mobile device is identified with an element (usually a ```div```) with the ```data-role="page"``` attribute:

```html
	<div data-role="page">
		...
	</div>
```
A single HTML document can contain either a single 'page' or, by stacking multiple divs with a ```data-role``` of ```"page"```, multiple 'pages' can be assembled and loaded together. This allows you to build a small site of application within a single document and jQuery Mobile will simply display the first 'page' it finds in the source order when the page loads. 

Here is an example of a 2 "page" site built with two jQuery Mobile divs navigated by linking to an ID placed on each page wrapper. Note that the IDs on the page wrappers are only needed to support the internal page linking and are optional if each page is a separate HTML document.

```html
<div data-role="page" id="foo">
   I'm the "foo" page. Since I'm the first page in the source order, I will be displayed onLoad. 
   <a href="#bar">Visit the bar "page"</a>
</div>

<div data-role="page" id="bar">
  I'm the "bar" page. I will be shown only if the anchor link on the <a href="#foo">foo</a> page is clicked. 
</div>
```

jQuery Mobile automates the process of animating between pages, loading external pages via AJAX and tracking page history to support the Back button and deep linking. If linking between 2 "pages" inside the same HTML document, the framework will simply animate between the two page divs. If a link points to an external HTML page, jQuery Mobile will unobtrusively formulate an AJAX request based on the link's ``href``` (Hijax), display the loading spinner, append the new page's content, apply the ```mobilize()``` function, then animate the page into view. In either situation, jQuery Mobile updates the page's URL hash to track the current page view and enable Back button support, deep-linking and bookmarking. Learn more about the technical details of the [[Page-Navigation-Model]].


**Page Structure** 

Within the "page" container, any valid HTML markup can be used, but for typical pages in jQuery Mobile, the immediate children of a "page" are divs with data-roles of ```"header"```, ```"content"```, and ```"footer"```.  

```html
	<div data-role="page">
		<div data-role="header">...</div>
		<div data-role="content">...</div>
		<div data-role="footer">...</div>
	</div>
```

**Header bar**

The ```header``` div is the optional bar at the top of the page that usually contains the page title text and buttons positioned in the the left or right of the bar for navigation or actions. The title text is coded as a heading element (H1-H6). All heading levels are all styled the same by default so you can pick the best semantic choice for your situation and maintain visual consistency. 

```html
	<div data-role="page">
		<div data-role="header">
			<h1>Page Title</h1>
		</div>
	</div>
```

By default, the header will be styled with the "a" color swatch (black in the default theme) because the header bar is normally primary in the visual hierarchy of a page. To set the header color to a different color in your theme, add the ```data-theme``` attribute and specify the letter of the theme swatch (a, b, c, etc.) and the framework will apply the correct theme classes. For example, this attribute will set the bar to swatch "b" (blue in the default theme):

		<div data-role="header" data-theme="b">
			<h1>Page Title</h1>
		</div>

Up to 2 buttons can be added to the header bar and each must be an anchor element that points to a valid URI. To place a button to the left of the title text -- DO WHAT? -- and to place one to the right -- DO WHAT? --. 

```html
	<div data-role="page">
		<div data-role="header">
			<h1>Page Title</h1>
			<a href="index.html">Home</a>
		</div>
	</div>
```
By default, any link added inside the header block will by automatically styled as a button that matches the bar color will adjust their width to fit the length of the button text and icons. To make a button stand out as a primary call to action, the ```data-theme``` attribute can be used to specify a contrasting button color from a different theme swatch. For example, if we set the header to theme "c" (light gray), both buttons would be styled as the "c" button by default. If we wanted the Save button to visually pop, we can override the color by setting the ```data-theme``` attribute to "b" (blue in our default theme) on the Save button's link.

```html
	<div data-role="page">
		<div data-role="header" data-theme="c">
			<h1>Page Title</h1>
			<a href="add-user.php">Cancel</a>
			<a href="add-user.php" data-theme="b">Save</a>
		</div>
	</div>
```

Buttons and have a few additional styling options accessed through ``data-``` attributes on the anchor:

* **data-icon** - specifies what icon to display: arrow-u (up), arrow-d (down), arrow-l (left), arrow-r (right), plus, minus (LINK TO AVAILABLE ICON CLASS REFERENCE)
* **data-iconpos** - position of the icon inside the button: left (default) or right of the text


```html
	<div data-role="page">
		<div data-role="header">
			<h1>Page Title</h1>
			<a href="add-user.php" data-icon="plus" data-iconpos="right">New</a>
		</div>
	</div>
```
The header bar sits in the page flow by default and can be scrolled out of view. Due to limitations of the current mobile browsers ```position:fixed``` and other techniques that would allow for fixed toolbars or internal scrolling regions are not an option. A few frameworks and plugins attempt to completely re-create the native scrolling behavior in JavaScript to achieve this effect but it is not yet lightweight or compatibile enough to include in jQuery Mobile but we are actively pursuing solutions that meet our criteria.

In the current release, we offer a plugin to make the header animate back into view after you scroll the page, like the original GMail floaty bar. To apply this behavior, add the data-```position="floaty"``` (ADD REAL DETAILS) attribute to the header or footer elements. When enabled, the bar will re-appear after each ```scrollStop``` event so the toolbar content is always available. The user can tap the page to toggle the visibility of the toolbars so they have control over the use of screen real estate.

** Content area **


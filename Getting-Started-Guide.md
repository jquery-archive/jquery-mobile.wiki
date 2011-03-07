**Introduction**

All pages in jQuery Mobile are built with clean, semantic HTML to ensure compatibility with pretty much any web-enabled device. In devices that interpret CSS and JavaScript, jQuery Mobile applies progressive enhancement techniques to unobtrusively transform the page into a rich, interactive experience that leverages the power of jQuery and CSS3. Accessibility features such as WAI-ARIA are also added when needed to ensure that the pages work for screen readers (e.g. VoiceOver in iOS) and other assistive technologies. Events are normalized in jQuery Mobile to streamline the process of supporting touch, mouse, and cursor focus-based user input methods with a simple API. The jQuery Mobile framework is designed to be very fast and easy enough to allow designers to build complex mobile-optimized web sites and apps with minimal JavaScript knowledge, yet powerful and extensible enough for experienced developers to build highly customized experiences.

The jQuery Mobile library uses a ```mobilize()``` function that automatically initializes plugins for all the jQuery Mobile widgets found on a page. HTML5 ```data-role``` attributes in HTML markup act as the trigger for the mobilize function. For example, a ```data-role="listview"``` attribute on an simple unordered list tells the ```mobilize()``` function to apply all the CSS classes and JavaScript behaviors required to transform a list of links into a finger-friendly mobile list view widget. Developers can choose to omit the ```mobilize()``` function and write their own tools to trigger the jQuery Mobile plugins, but it is a convenient way to unobtrusively apply the plugins in consistent way.

Every layout and widget is designed around a new object-oriented CSS framework to support rich theming of sites and applications built with jQuery Mobile. Theming works similarly to the jQuery UI ThemeRoller system but with a few important improvements:

* Richer designs are now possible because themes now include multiple color "swatches": 4 bars with matching buttons for each, 3 content areas that can be freely mixed and matched to create visual texture
* Additional theme swatches can be added (up to 26) to add almost unlimited more variety to designs
* All backgrounds now use CSS3 gradients to dramatically reduce file size and number of server requests 
* A simplified icon set only includes the most commonly used icons in either black or white colors to reduce the image weight

EXPLAIN THEMING WITH DIAGRAM AND FUTURE THEMEROLLER TOOL.

**Basic page structure**

Following HTML markup conventions is essential to this approach because markup is the primary mechanism used to configure the mobile experience in jQuery Mobile. Validate your code and always avoid the use of inline styles or inline JavaScript event handlers to ensure the best results. 

A jQuery Mobile site starts with an HTML5 'doctype'. In the 'head', references to jQuery, jQuery Mobile and the mobile theme CSS are all required to start things off:

```html
	<!DOCTYPE html> 
	<html> 
		<head> 
			<meta charset="UTF-8" />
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

Within the "page" container, any valid HTML markup can be used, but for typical pages in jQuery Mobile, the immediate children of a "page" are divs with data-roles of ```"header"```, ```"content"```, and ```"footer"```.  

```html
	<div data-role="page">
		<div data-role="header">...</div>
		<div data-role="content">...</div>
		<div data-role="footer">...</div>
	</div>
```

A single HTML document can contain either a single 'page' or, by stacking multiple divs with a ```data-role``` of ```"page"```, multiple 'pages' can be assembled and loaded together. This allows you to build a small site or application within a single document and jQuery Mobile will simply display the first 'page' it finds in the source order when the page loads. 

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

jQuery Mobile automates the process of animating between pages, loading external pages via Ajax and tracking page history to support the Back button and deep linking. If linking between 2 "pages" inside the same HTML document, the framework will simply animate between the two page divs. If a link points to an external HTML page, jQuery Mobile will unobtrusively formulate an Ajax request based on the link's ``href``` (Hijax), display the loading spinner, append the new page's content, apply the ```mobilize()``` function, then animate the page into view. In either situation, jQuery Mobile updates the page's URL hash to track the current page view and enable Back button support, deep-linking and bookmarking. Learn more about the technical details of the [[Page-Navigation-Model]].




**Header bar**

The ```header``` div is an optional bar at the top of the page that usually contains the page title text and buttons positioned in the the left or right of the bar for navigation or actions. The title text is normally an H1 heading element but it's possible to use any heading level (H1-H6) to allow for semantic flexibility. For example, a page containing multiple mobile 'pages' may use a H1 element on the home 'page' and a H2 element on the secondary pages. All heading levels are styled identically by default to maintain visual consistency.

```html
	<div data-role="page">
		<div data-role="header">
			<h1>Page Title</h1>
		</div>
	</div>
```

A header bar will be styled by default with the theme's "a" color swatch (black in the default theme) because the header is typically primary in the visual hierarchy of a page. To set the header bar to a different color in your theme, add the ```data-theme``` attribute and specify the letter of the theme swatch (a, b, c, etc.). For example, this will set the bar to swatch "b" (blue in the default theme):

```html
		<div data-role="header" data-theme="b">
			<h1>Page Title</h1>
		</div>
```

In the standard header configuration, there are slots for up to two buttons that sit on either side of the text heading. Each button is an ```anchor``` element that points to a valid ```URI```. The button's width fits the length of the text and icons it contains. The header plugin looks for immediate children of the header container and will automatically set the first button found in the left slot and the second in the right slot. In this example, the Home button will appear in the left slot and Edit will appear in the right slot. If you want to add custom HTML markup (or embed a widget like Nav Bar) into the header bar, simply wrap the markup in a container ```div``` and the plugin won't apply the automatic button slot logic.

```html
	<div data-role="page">
		<div data-role="header">
			<a href="index.php">Home</a>
			<h1>Page Title</h1>
			<a href="edit.php">Edit</a>
		</div>
	</div>
```

The button position can also be controlled by adding classes to the button anchors. This is especially useful if there isn't a left button and you only want a button in the right slot. To specify the button position, add the class of ```ui-btn-left``` or ```ui-btn-right``` to the anchor. 

```html
	<div data-role="page">
		<div data-role="header">
			<h1>Page Title</h1>
			<a href="tools.php" class="ui-btn-right">Tools</a>
		</div>
	</div>
```

Any link added inside the header block will be automatically styled as a button that matches the color of the bar's theme swatch. To make a button stand out as a primary call to action, the ```data-theme``` attribute can be used to specify a contrasting button color from a different theme swatch. For example, if we set the header to theme "c" (light gray), both buttons would be styled as the "c" button by default. If we wanted the Save button to visually pop, we can override the color by setting the ```data-theme``` attribute to "b" (blue in our default theme) on the Save button's anchor.

```html
	<div data-role="page">
		<div data-role="header" data-theme="c">
			<a href="index.php">Cancel</a>
			<h1>Page Title</h1>
			<a href="add-user.php" data-theme="b">Save</a>
		</div>
	</div>
```

Icons can be added to buttons by adding a ```data-icon``` attribute on the anchor to specify what icon to display. There are a handful of icons included in the framework: ```arrow-u``` (up), ```arrow-d``` (down), ```arrow-l``` (left), ```arrow-r``` (right), ```plus```, ```minus```, ```delete```, ```search```(magnifying glass). To minimize the download size of the core icons, jQuery Mobile only includes these icons in white and automatically adds a semi-transparent black circle behind the icon to make sure it has good contrast on all background colors. 

By default, icons in buttons are added to the left of the text, but the ```data-iconpos``` attribute specifies the icon position: ```left``` or ```right``` of the text. To create an icon-only button, set the ```data-iconpos``` to ```notext``` and the button plugin will hide the text and add it as a ```title``` attribute on the link to provide context for screen readers and devices that support tooltips. In this example, we're adding a plus (+) icon and positioning it to the right of the text with our ```data-``` attributes on the link.

```html
	<div data-role="page">
		<div data-role="header">
			<h1>Page Title</h1>
			<a href="add-user.php" data-icon="plus" data-iconpos="right">New</a>
		</div>
	</div>
```

To use custom icons, specify a ```data-icon``` value that has a unique name like ```myapp-email``` and the button plugin will generate a class by prefixing ```ui-icon-``` to the ```data-icon``` value and apply it to the button. You can then write a CSS rule that targets the ```ui-icon-myapp-email``` class to specify the icon background source. To maintain visual consistency, create a white icon 18x18 pixels saved as a PNG-8 with alpha transparency.

The header bar sits in the page flow by default and can be scrolled out of view. Due to limitations of the current mobile browsers ```position:fixed``` and other techniques that would allow for fixed toolbars or internal scrolling regions are not an option. A few frameworks and plugins attempt to completely re-create the native scrolling behavior in JavaScript to achieve this effect but it is not yet lightweight or compatibile enough to include in jQuery Mobile, but we are actively pursuing solutions that meet our criteria.

In the current release, we offer a plugin to make the header animate back into view after you scroll the page, like the original Gmail floaty bar. To apply this behavior, add the ```data-position="fixed-fade"``` (defaults to ```inline```) attribute to the header or footer elements. When enabled, the bar will re-appear after each ```scrollStop``` event so the toolbar content is always available. The user can tap the page to toggle the visibility of the toolbars so they have control over the use of screen real estate.

The Nav Bar widget can be added to the page to provide a navigation bar that accommodates an unlimited number of options in a compact element. We recommend placing the nav bar inside the header, content, or footer of the page. LINK TO DOCS FOR THIS.

** Content area **

The Content Area is essentially the body of the 'page' and can contain custom HTML markup in addition to standard jQuery Mobile widgets. The framework includes a number of common mobile design patterns as widgets for ease of implementation:

* **List views** are used for listing information, providing navigation and displaying result sets. In the most basic form, a list is an unordered list where each item can contain a range of content such as titles, descriptions, thumbnails, counts, or other data. By adding a link to content inside a list item, the list becomes a navigation component that allows the whole list row to become clickable. The framework also supports split buttons that provides two linked paths for each row, nested and Ajax lists, and adds the ability to easily add a search filter capability that automatically winnows the list as you type. LINK TO WIDGET PAGE

* **Forms** are used for collecting user input and the framework includes fully themed and finger-friendly versions of all standard HTML form elements (text input, textarea, select, checkbox, radio button) and adds a few advanced form widgets (slider, flip switch, button toggles, search field). All forms elements start with semantic HTML markup to ensure that they will be functional and clearly organized in the absence of advanced scripts and styles. The Live Form plugin makes it easy to Ajax-ify forms so they submit based on user actions and process the Ajax response in a simple way. LINK TO WIDGET PAGE

For custom page layouts, it's simple to add any HTML markup to the ```content``` container and apply styles to format the page. By default, the ```content```container is pretty much unstyled so there is no padding on the container (to allow for full-width widgets like list views) and none of the theme fonts and styles will be applied. This is by design because it minimizes style conflicts and gives us a "blank slate" for styling the content area.

```html
	<div data-role="page">
		<div data-role="header">My page</div>
		<div data-role="content">
		  I look unstyled and don't have padding.
		</div><!-- end content -->
	</div><!-- end page -->
```

To add standard block padding to the content area, add the ```class=ui-body```  attribute to the content container. To apply a theme color swatch to this page, add the ```data-theme="c"``` (or any other theme swatch letter) to the parent 'page' container to specify the page background color, font styles and link colors inside the content area. It's best to add the theme class to the page container instead of the content container to ensure that the page background color and gradient extend for the full height of the window.

```html
	<div data-role="page" data-theme="c">
		<div data-role="header">My page</div>
		<div data-role="content"  class="ui-body">
			I look nicely padded and super stylish.
		</div><!-- end content -->
	</div><!-- end page -->
```
Now that the page content block is styled, you can add any HTML markup you want to built a page -- headers, lists, tables, etc. The framework provides a simple way to build CSS based columns through the ```grid``` block styles. Grids have preset configurations for 2 and 3 column layouts that can be used in any situation that requires columns. To build a 2 column (50/50%) layout, start by wrapping the column content in a parent container with a ```class``` of ```ui-grid-a``` with child containers classed with ```ui-block-a``` for the first column and and ```ui-block-b``` for the second.

```html
	<div data-role="page" data-theme="c">
		<div data-role="header">My page</div>
		<div data-role="content"  class="ui-body">
			<div class="ui-grid-a">
				<div class="ui-block-a">I'm the 1st column</div>
				<div class="ui-block-b">I'm the 2nd column</div>
			</div><!-- end ui-grid-a wrapper -->
		</div><!-- end content -->
	</div><!-- end page -->
```
There is a second grid for a 3 column layout (33/33/33%) that uses the same confuguration but uses ```class=ui-grid-b``` on the parent and 3 child wrappers, each with ```ui-block-a/b/c``` for the column child containers.


** Footer **

The page footer is very similar to the header in terms of options and configuration. The primary differences are that the footer is designed to be less structured than the header to allow for more flexibility, so the framework doesn't automatically place buttons to the left or right based on source order as it does in the header. A footer is identified with the ```data-role="footer``` attribute and can contain any markup.

```html
	<div data-role="footer">
	   ...
	</div>
```
One common scenario is to have a few buttons in the footer. Just like the header, adding a set of anchor links inside the footer bar will trigger the ```mobilize()``` function to transform the links into the styled mobile buttons. In the footer, each button will be as wide as the text and icon contents and the buttons will sit side-by-side because each has the CSS ```display:inline-block``` property. 

```html
	<div data-role="footer">
		<a href="index.html" data-icon="plus">New</a>
		<a href="index.html" data-icon="delete">Delete</a>
		<a href="index.html" data-icon="search">Search</a>
	</div>

```
In situations where the footer is being used as a global navigation element, you may want the footer to appear like it is fixed in place between page transitions. This can be accomplished by using the persistent footer feature included in jQuery Mobile. To make a footer appear to stay in place between transitions, simply add the ```data-id``` attribute to the footer of both pages and use the same ```id``` value for each. For example, by adding ```data-id="myfooter"``` to the current page and the target page, the framework will keep the footer anchors in the same spot during the page animation. This effect will only work correctly if the header and footer toolbars are set to sticky so they are in view during the transition.


The team has decided to release Alpha 4 because we're introducing a few global changes and want to give developers time to adjust and test these thoroughly before moving on to a Beta release. In addition to a bunch of bug fixes, there are a few important changes:

<h3>Namespaced data- attributes</h3>
To avoid any potential HTML5 data attribute naming collisions with other frameworks or plugins, we're adding an optional configuration option to allow developers to add a namespace to these attributes. A new method called <code>elem.mobileData</code> provides our namespaced proxy to jQuery's <code>data()</code> in core which allows the the namespace to be modified. To prevent breaking all the existing jQuery Mobile sites out there, we're defaulting to an empty namespace so the current attribute conventions won't change. For example, you can continue to use the <code>data-icon</code> attribute by default, but if you choose to add a global namespace (eg. "foo"), then the attributes would look like this: <code>data-foo-icon</code>. This is similar to how jQuery handles noConflictMode: opt into adding this feature if you need it. Making this configurabe is <a href="http://dev.w3.org/html5/spec/Overview.html#embedding-custom-non-visible-data-with-the-data-attributes">recommended by the W3C</a>: 

<blockquote>"library authors are also encouraged to make the exact name used in the attribute names customizable, so that libraries whose authors unknowingly picked the same name can be used on the same page, and so that multiple versions of a particular library can be used on the same page even when those versions are not mutually compatible"</blockquote>

<h3>Normalized touch/mouse event system</h3>
In jQuery Mobile, we need to support both touch and mouse events within all our components because many mobile devices support both types of user input. Mouse events work everywhere, but don’t provide the real-time feedback/response that is necessary to make things feel snappy when the user is touching the screen. However, supporting both touch and mouse events is a big headache because it complicates event handling, especially when you consider how different each mobile platform is with dispatching events. 

We've spent a lot of time recently creating a completely synthetic set of "virtual" events that normalize touch and mouse events across all the major platforms to provide a simple and consistent way to handle user input. This new event system will be rolled out as part of Alpha 4 so we can have a lot of time to refine the system. 

To learn more about the details of event handling, Kin Blas, an Adobe developer and primary contributor of jQuery Mobile team, has <a href="http://blogs.adobe.com/adobeandjquery/">blogging about the process</a> and it's worth a read to really understand the complexity we're trying to solve.

<h3>Native select menus by default</h3>

The custom select menus included in jQuery Mobile are great because they allow us to create a consistent, themeable menu that can support multiple-selection, placeholder attributes and other features. The downside is that this feature adds complexity which means slower performance and more opportunities for bugs. In Alpha 2, we introduced the ability to keep the custom-styled select button that would open the native select menu when activated by adding the <code>data-nativemenu="true"</code> attribute to a select. 

In Alpha 4, we're making this the <strong>default</strong> behavior of select menus to ensure the fastest and most compatible experience out of the box. This will impact existing sites built with jQuery Mobile, so if you upgrade and want to keep the custom menus, be sure to add the <code>data-nativemenu="false"</code> attribute your selects or set this as the global default via the CODEGOESEHRE.




Auto-generated Back button in the header now has a configurable theme 
By default, generated back buttons match the swatch letter of the header toolbar. If you'd like to configure the back button theme swatch, you can use: <code>$.mobile.page.prototype.options.backBtnTheme = "a";</code>. If you're doing this programmatically, set this option inside the mobileinit event handler. (thanks mariozaizar)

List view anchor markup optimizations
For any list that uses complex formatting like thumbnails, text hierarchy, split buttons, etc. there is a new markup convention where we wrap the anchor around all the content in the list item (split buttons have two sibling anchors within a list item). Previously, we had many workarounds that dealt with anchor elements not filling the whole list dimension that required the framework to trigger clicks and mimic default anchor clicking when not using Ajax. Now, thanks to HTML5, we can just use simple anchors that wrap our list content so all the default link behaviors and features will work as expected. Note that you will need to update your markup before upgrading to alpha 4.

Listview cursor fixes
Read-only lists and list dividers get the default cursor now to indicate they aren't clickable.

Nested lists can handle all types of formatting 
Previously, only basic list markup would work in nested list markup but not you can use images, text hierarchy, count bubbles and all other list formatting - http://jquerymobile.com/test/docs/lists/lists-nested.html

List search filter improvements
Improved styling for search filter input on inset lists. The search filter placeholder text can now be configured by adding the data-attribute data-filter-placeholder attribute on your listview or binding to the mobileinit event and set the $.mobile.listview.prototype.options.filterPlaceholder option to a string of your choosing. (thanks Ernesto Jiménez) http://jquerymobile.com/test/#docs/lists/docs-lists.html

Free-form list images  
All images in a list item were being styled as thumbnails but now this style is only applied if image tag an immediate child of the list item or link. This fixes the problem when you want multiple images on each li element, like a 5 star rating for each element for example. Now to add multiple images you just have to put them in a div and the framework won't apply any special styling.

Dialog hash tracking improvements
Fixed a number of issues where the dialogs we not being properly tracked in the hash history and should work as expected. DIalogs are purposely not deep-linkable, but you can navigate away from them with the browser's Back button by tapping into the history stack. 

Dialog's close button text can be set through option or data attribute
The option can be configured for all dialogs by binding to the <code>mobileinit</code> event and setting the <code>$.mobile.dialog.prototype.options.closeBtnText</code> property to a string of your choosing, or you can place the data attribute <code>data-close-btn-text</code> to configure the text from your markup.

Custom select menus now work well within dialogs
Both the small, overlay style and full-page select menus work correctly within dialogs now that the hash tracking has been patched up - http://jquerymobile.com/test/docs/pages/dialog-with-select.html

Select improvements - IMPORTANT
The onChange event is now fired reliably on selects. By default, all selects now open the native browser menu picker by default for better responsiveness, performance and compatibility. To use custom menus on a specific select, just add the data-native-menu="false" attribute. Alternately, this can also programmatically set the select menu's nativeMenu configuration option to false in a callback bound to the mobileinit event to achieve the same effect. http://jquerymobile.com/test/docs/forms/forms-selects.html

Disabled buttons now styled appropriately
When a button has the disabled attribute, it will now look disabled. If you dynamically disable a button, just call the button refresh() method to have the styles applied.
 
Form target, method, action fixes and transition support
Forms with the method or action is undefined will now work without errors. Added support for the target attribute on forms (such as target="_blank"). When set, the form handler simply allows the native handling to apply. Unlike anchors however, the rel attribute is not allowed on forms. If you're purely looking to submit a single form without ajax, you can use the data-ajax="false" attribute as well. Also added support for data-transition and data-direction on form elements to allow the page transition to be controlled when a form is submitted.

Navbar improvements
Adds a fallback for navbars that have one item, so they simply fill 100% (thanks kennedyr)

Grid fixes
Empty layout grids don't collapse now, even if they don't contain any content

Collapsible fixes
Fixed event issues that prevented scrolling and/or toggled collapsibles open then closed on a single tap.

Page backgrounds now fill the height of the browser
Regardless of page content length, the page backgrounds and general page height fills the height of the browser. This was a particular issue with dialogs.

Ajax error message text is now configurable
A global option is now added for pageLoadErrorMessage (<em>string</em>, default: "Error Loading Page")

Major simplification of jqmData method
Added new methods for jqmRemoveData, and also their $-namepaced utility methods, including $.jqmHasData. Commit includes 20 new unit tests included to test compatibility with jQuery core's data methods.

Icon cleanup and new HD icons for radio and checkbox icons
We now support retina display (Hd) icons for all icons and the check/radio elements. Merged the checkbox and radio button images into the 18 and 32px icon sprites to reduce requests and pre-load these images for better responsiveness. Themes only require 6 images total (SD + HS versions of the black and white icon sprites, ajax loader and search icon). Search icon will be dropped by beta to use the sprite version to get us to five total. Updated the retina sprite CSS selector targeting to specifically apply only to the icons in the sprite, and nothing broader to no tinterfere with custom icons (thanks adammessinger)

Meta viewport tag changes - IMPORTANT
WP7 doesn't recognize dynamically injected viewport meta tags so we now recommend placing the meta tags on each page instead of using the dynamic tags included int he global config. To avoid breaking existing sites, the framework looks to see if the meta tag is in the markup and will inject one only if one isn't present. NOTE: We will be deprecating the meta inject feature (metaViewportContent) and will remove it by 1.0.






Auto-generated Back button in the header now has a configurable theme 
By default, generated back buttons match the swatch letter of the header toolbar. If you'd like to configure the back button theme swatch, you can use: <code>$.mobile.page.prototype.options.backBtnTheme = "a";</code>. If you're doing this programmatically, set this option inside the mobileinit event handler. (thanks mariozaizar)

List view anchor markup optimizations
For any list that uses complex formatting like thumbnails, text hierarchy, split buttons, etc. there is a new markup convention where we wrap the anchor around all the content in the list item (split buttons have two sibling anchors within a list item). Previously, we had many workarounds that dealt with anchor elements not filling the whole list dimension that required the framework to trigger clicks and mimic default anchor clicking when not using Ajax. Now, thanks to HTML5, we can just use simple anchors that wrap our list content so all the default link behaviors and features will work as expected. Note that you will need to update your markup before upgrading to alpha 4.

Listview cursor fixes
Read-only lists and list dividers get the default cursor now to indicate they aren't clickable.

Nested lists can handle all types of formatting 
Previously, only basic list markup would work in nested list markup but not you can use images, text hierarchy, count bubbles and all other list formatting - http://jquerymobile.com/test/docs/lists/lists-nested.html

List search filter improvements
Improved styling for search filter input on inset lists. The search filter placeholder text can now be configured by adding the data-attribute data-filter-placeholder attribute on your listview or binding to the mobileinit event and set the $.mobile.listview.prototype.options.filterPlaceholder option to a string of your choosing. (thanks Ernesto Jiménez) http://jquerymobile.com/test/#docs/lists/docs-lists.html

Free-form list images  
All images in a list item were being styled as thumbnails but now this style is only applied if image tag an immediate child of the list item or link. This fixes the problem when you want multiple images on each li element, like a 5 star rating for each element for example. Now to add multiple images you just have to put them in a div and the framework won't apply any special styling.

Dialog hash tracking improvements
Fixed a number of issues where the dialogs we not being properly tracked in the hash history and should work as expected. DIalogs are purposely not deep-linkable, but you can navigate away from them with the browser's Back button by tapping into the history stack. 

Dialog's close button text can be set through option or data attribute
The option can be configured for all dialogs by binding to the <code>mobileinit</code> event and setting the <code>$.mobile.dialog.prototype.options.closeBtnText</code> property to a string of your choosing, or you can place the data attribute <code>data-close-btn-text</code> to configure the text from your markup.

Custom select menus now work well within dialogs
Both the small, overlay style and full-page select menus work correctly within dialogs now that the hash tracking has been patched up - http://jquerymobile.com/test/docs/pages/dialog-with-select.html

Select improvements - IMPORTANT
The onChange event is now fired reliably on selects. By default, all selects now open the native browser menu picker by default for better responsiveness, performance and compatibility. To use custom menus on a specific select, just add the data-native-menu="false" attribute. Alternately, this can also programmatically set the select menu's nativeMenu configuration option to false in a callback bound to the mobileinit event to achieve the same effect. http://jquerymobile.com/test/docs/forms/forms-selects.html

Disabled buttons now styled appropriately
When a button has the disabled attribute, it will now look disabled. If you dynamically disable a button, just call the button refresh() method to have the styles applied.
 
Form target, method, action fixes and transition support
Forms with the method or action is undefined will now work without errors. Added support for the target attribute on forms (such as target="_blank"). When set, the form handler simply allows the native handling to apply. Unlike anchors however, the rel attribute is not allowed on forms. If you're purely looking to submit a single form without ajax, you can use the data-ajax="false" attribute as well. Also added support for data-transition and data-direction on form elements to allow the page transition to be controlled when a form is submitted.

Navbar improvements
Adds a fallback for navbars that have one item, so they simply fill 100% (thanks kennedyr)

Grid fixes
Empty layout grids don't collapse now, even if they don't contain any content

Collapsible fixes
Fixed event issues that prevented scrolling and/or toggled collapsibles open then closed on a single tap.

Page backgrounds now fill the height of the browser
Regardless of page content length, the page backgrounds and general page height fills the height of the browser. This was a particular issue with dialogs.

Ajax error message text is now configurable
A global option is now added for pageLoadErrorMessage (<em>string</em>, default: "Error Loading Page")

Major simplification of jqmData method
Added new methods for jqmRemoveData, and also their $-namepaced utility methods, including $.jqmHasData. Commit includes 20 new unit tests included to test compatibility with jQuery core's data methods.

Icon cleanup and new HD icons for radio and checkbox icons
We now support retina display (Hd) icons for all icons and the check/radio elements. Merged the checkbox and radio button images into the 18 and 32px icon sprites to reduce requests and pre-load these images for better responsiveness. Themes only require 6 images total (SD + HS versions of the black and white icon sprites, ajax loader and search icon). Search icon will be dropped by beta to use the sprite version to get us to five total. Updated the retina sprite CSS selector targeting to specifically apply only to the icons in the sprite, and nothing broader to no tinterfere with custom icons (thanks adammessinger)

Meta viewport tag changes - IMPORTANT
WP7 doesn't recognize dynamically injected viewport meta tags so we now recommend placing the meta tags on each page instead of using the dynamic tags included int he global config. To avoid breaking existing sites, the framework looks to see if the meta tag is in the markup and will inject one only if one isn't present. NOTE: We will be deprecating the meta inject feature (metaViewportContent) and will remove it by 1.0.






Auto-generated Back button in the header now has a configurable theme 
By default, generated back buttons match the swatch letter of the header toolbar. If you'd like to configure the back button theme swatch, you can use: <code>$.mobile.page.prototype.options.backBtnTheme = "a";</code>. If you're doing this programmatically, set this option inside the mobileinit event handler. (thanks mariozaizar)

List view anchor markup optimizations
For any list that uses complex formatting like thumbnails, text hierarchy, split buttons, etc. there is a new markup convention where we wrap the anchor around all the content in the list item (split buttons have two sibling anchors within a list item). Previously, we had many workarounds that dealt with anchor elements not filling the whole list dimension that required the framework to trigger clicks and mimic default anchor clicking when not using Ajax. Now, thanks to HTML5, we can just use simple anchors that wrap our list content so all the default link behaviors and features will work as expected. Note that you will need to update your markup before upgrading to alpha 4.

Listview cursor fixes
Read-only lists and list dividers get the default cursor now to indicate they aren't clickable.

Nested lists can handle all types of formatting 
Previously, only basic list markup would work in nested list markup but not you can use images, text hierarchy, count bubbles and all other list formatting - http://jquerymobile.com/test/docs/lists/lists-nested.html

List search filter improvements
Improved styling for search filter input on inset lists. The search filter placeholder text can now be configured by adding the data-attribute data-filter-placeholder attribute on your listview or binding to the mobileinit event and set the $.mobile.listview.prototype.options.filterPlaceholder option to a string of your choosing. (thanks Ernesto Jiménez) http://jquerymobile.com/test/#docs/lists/docs-lists.html

Free-form list images  
All images in a list item were being styled as thumbnails but now this style is only applied if image tag an immediate child of the list item or link. This fixes the problem when you want multiple images on each li element, like a 5 star rating for each element for example. Now to add multiple images you just have to put them in a div and the framework won't apply any special styling.

Dialog hash tracking improvements
Fixed a number of issues where the dialogs we not being properly tracked in the hash history and should work as expected. DIalogs are purposely not deep-linkable, but you can navigate away from them with the browser's Back button by tapping into the history stack. 

Dialog's close button text can be set through option or data attribute
The option can be configured for all dialogs by binding to the <code>mobileinit</code> event and setting the <code>$.mobile.dialog.prototype.options.closeBtnText</code> property to a string of your choosing, or you can place the data attribute <code>data-close-btn-text</code> to configure the text from your markup.

Custom select menus now work well within dialogs
Both the small, overlay style and full-page select menus work correctly within dialogs now that the hash tracking has been patched up - http://jquerymobile.com/test/docs/pages/dialog-with-select.html

Select improvements - IMPORTANT
The onChange event is now fired reliably on selects. By default, all selects now open the native browser menu picker by default for better responsiveness, performance and compatibility. To use custom menus on a specific select, just add the data-native-menu="false" attribute. Alternately, this can also programmatically set the select menu's nativeMenu configuration option to false in a callback bound to the mobileinit event to achieve the same effect. http://jquerymobile.com/test/docs/forms/forms-selects.html

Disabled buttons now styled appropriately
When a button has the disabled attribute, it will now look disabled. If you dynamically disable a button, just call the button refresh() method to have the styles applied.
 
Form target, method, action fixes and transition support
Forms with the method or action is undefined will now work without errors. Added support for the target attribute on forms (such as target="_blank"). When set, the form handler simply allows the native handling to apply. Unlike anchors however, the rel attribute is not allowed on forms. If you're purely looking to submit a single form without ajax, you can use the data-ajax="false" attribute as well. Also added support for data-transition and data-direction on form elements to allow the page transition to be controlled when a form is submitted.

Navbar improvements
Adds a fallback for navbars that have one item, so they simply fill 100% (thanks kennedyr)

Grid fixes
Empty layout grids don't collapse now, even if they don't contain any content

Collapsible fixes
Fixed event issues that prevented scrolling and/or toggled collapsibles open then closed on a single tap.

Page backgrounds now fill the height of the browser
Regardless of page content length, the page backgrounds and general page height fills the height of the browser. This was a particular issue with dialogs.

Ajax error message text is now configurable
A global option is now added for pageLoadErrorMessage (<em>string</em>, default: "Error Loading Page")

Major simplification of jqmData method
Added new methods for jqmRemoveData, and also their $-namepaced utility methods, including $.jqmHasData. Commit includes 20 new unit tests included to test compatibility with jQuery core's data methods.

Icon cleanup and new HD icons for radio and checkbox icons
We now support retina display (Hd) icons for all icons and the check/radio elements. Merged the checkbox and radio button images into the 18 and 32px icon sprites to reduce requests and pre-load these images for better responsiveness. Themes only require 6 images total (SD + HS versions of the black and white icon sprites, ajax loader and search icon). Search icon will be dropped by beta to use the sprite version to get us to five total. Updated the retina sprite CSS selector targeting to specifically apply only to the icons in the sprite, and nothing broader to no tinterfere with custom icons (thanks adammessinger)

Meta viewport tag changes - IMPORTANT
WP7 doesn't recognize dynamically injected viewport meta tags so we now recommend placing the meta tags on each page instead of using the dynamic tags included int he global config. To avoid breaking existing sites, the framework looks to see if the meta tag is in the markup and will inject one only if one isn't present. NOTE: We will be deprecating the meta inject feature (metaViewportContent) and will remove it by 1.0.






Auto-generated Back button in the header now has a configurable theme 
By default, generated back buttons match the swatch letter of the header toolbar. If you'd like to configure the back button theme swatch, you can use: <code>$.mobile.page.prototype.options.backBtnTheme = "a";</code>. If you're doing this programmatically, set this option inside the mobileinit event handler. (thanks mariozaizar)

List view anchor markup optimizations
For any list that uses complex formatting like thumbnails, text hierarchy, split buttons, etc. there is a new markup convention where we wrap the anchor around all the content in the list item (split buttons have two sibling anchors within a list item). Previously, we had many workarounds that dealt with anchor elements not filling the whole list dimension that required the framework to trigger clicks and mimic default anchor clicking when not using Ajax. Now, thanks to HTML5, we can just use simple anchors that wrap our list content so all the default link behaviors and features will work as expected. Note that you will need to update your markup before upgrading to alpha 4.

Listview cursor fixes
Read-only lists and list dividers get the default cursor now to indicate they aren't clickable.

Nested lists can handle all types of formatting 
Previously, only basic list markup would work in nested list markup but not you can use images, text hierarchy, count bubbles and all other list formatting - http://jquerymobile.com/test/docs/lists/lists-nested.html

List search filter improvements
Improved styling for search filter input on inset lists. The search filter placeholder text can now be configured by adding the data-attribute data-filter-placeholder attribute on your listview or binding to the mobileinit event and set the $.mobile.listview.prototype.options.filterPlaceholder option to a string of your choosing. (thanks Ernesto Jiménez) http://jquerymobile.com/test/#docs/lists/docs-lists.html

Free-form list images  
All images in a list item were being styled as thumbnails but now this style is only applied if image tag an immediate child of the list item or link. This fixes the problem when you want multiple images on each li element, like a 5 star rating for each element for example. Now to add multiple images you just have to put them in a div and the framework won't apply any special styling.

Dialog hash tracking improvements
Fixed a number of issues where the dialogs we not being properly tracked in the hash history and should work as expected. DIalogs are purposely not deep-linkable, but you can navigate away from them with the browser's Back button by tapping into the history stack. 

Dialog's close button text can be set through option or data attribute
The option can be configured for all dialogs by binding to the <code>mobileinit</code> event and setting the <code>$.mobile.dialog.prototype.options.closeBtnText</code> property to a string of your choosing, or you can place the data attribute <code>data-close-btn-text</code> to configure the text from your markup.

Custom select menus now work well within dialogs
Both the small, overlay style and full-page select menus work correctly within dialogs now that the hash tracking has been patched up - http://jquerymobile.com/test/docs/pages/dialog-with-select.html

Select improvements - IMPORTANT
The onChange event is now fired reliably on selects. By default, all selects now open the native browser menu picker by default for better responsiveness, performance and compatibility. To use custom menus on a specific select, just add the data-native-menu="false" attribute. Alternately, this can also programmatically set the select menu's nativeMenu configuration option to false in a callback bound to the mobileinit event to achieve the same effect. http://jquerymobile.com/test/docs/forms/forms-selects.html

Disabled buttons now styled appropriately
When a button has the disabled attribute, it will now look disabled. If you dynamically disable a button, just call the button refresh() method to have the styles applied.
 
Form target, method, action fixes and transition support
Forms with the method or action is undefined will now work without errors. Added support for the target attribute on forms (such as target="_blank"). When set, the form handler simply allows the native handling to apply. Unlike anchors however, the rel attribute is not allowed on forms. If you're purely looking to submit a single form without ajax, you can use the data-ajax="false" attribute as well. Also added support for data-transition and data-direction on form elements to allow the page transition to be controlled when a form is submitted.

Navbar improvements
Adds a fallback for navbars that have one item, so they simply fill 100% (thanks kennedyr)

Grid fixes
Empty layout grids don't collapse now, even if they don't contain any content

Collapsible fixes
Fixed event issues that prevented scrolling and/or toggled collapsibles open then closed on a single tap.

Page backgrounds now fill the height of the browser
Regardless of page content length, the page backgrounds and general page height fills the height of the browser. This was a particular issue with dialogs.

Ajax error message text is now configurable
A global option is now added for pageLoadErrorMessage (<em>string</em>, default: "Error Loading Page")

Major simplification of jqmData method
Added new methods for jqmRemoveData, and also their $-namepaced utility methods, including $.jqmHasData. Commit includes 20 new unit tests included to test compatibility with jQuery core's data methods.

Icon cleanup and new HD icons for radio and checkbox icons
We now support retina display (Hd) icons for all icons and the check/radio elements. Merged the checkbox and radio button images into the 18 and 32px icon sprites to reduce requests and pre-load these images for better responsiveness. Themes only require 6 images total (SD + HS versions of the black and white icon sprites, ajax loader and search icon). Search icon will be dropped by beta to use the sprite version to get us to five total. Updated the retina sprite CSS selector targeting to specifically apply only to the icons in the sprite, and nothing broader to no tinterfere with custom icons (thanks adammessinger)

Meta viewport tag changes - IMPORTANT
WP7 doesn't recognize dynamically injected viewport meta tags so we now recommend placing the meta tags on each page instead of using the dynamic tags included int he global config. To avoid breaking existing sites, the framework looks to see if the meta tag is in the markup and will inject one only if one isn't present. NOTE: We will be deprecating the meta inject feature (metaViewportContent) and will remove it by 1.0.


Auto-generated Back button in the header now has a configurable theme 
By default, generated back buttons match the swatch letter of the header toolbar. If you'd like to configure the back button theme swatch, you can use: <code>$.mobile.page.prototype.options.backBtnTheme = "a";</code>. If you're doing this programmatically, set this option inside the mobileinit event handler. (thanks mariozaizar)

List view anchor markup optimizations
For any list that uses complex formatting like thumbnails, text hierarchy, split buttons, etc. there is a new markup convention where we wrap the anchor around all the content in the list item (split buttons have two sibling anchors within a list item). Previously, we had many workarounds that dealt with anchor elements not filling the whole list dimension that required the framework to trigger clicks and mimic default anchor clicking when not using Ajax. Now, thanks to HTML5, we can just use simple anchors that wrap our list content so all the default link behaviors and features will work as expected. Note that you will need to update your markup before upgrading to alpha 4.

Listview cursor fixes
Read-only lists and list dividers get the default cursor now to indicate they aren't clickable.

Nested lists can handle all types of formatting 
Previously, only basic list markup would work in nested list markup but not you can use images, text hierarchy, count bubbles and all other list formatting - http://jquerymobile.com/test/docs/lists/lists-nested.html

List search filter improvements
Improved styling for search filter input on inset lists. The search filter placeholder text can now be configured by adding the data-attribute data-filter-placeholder attribute on your listview or binding to the mobileinit event and set the $.mobile.listview.prototype.options.filterPlaceholder option to a string of your choosing. (thanks Ernesto Jiménez) http://jquerymobile.com/test/#docs/lists/docs-lists.html

Free-form list images  
All images in a list item were being styled as thumbnails but now this style is only applied if image tag an immediate child of the list item or link. This fixes the problem when you want multiple images on each li element, like a 5 star rating for each element for example. Now to add multiple images you just have to put them in a div and the framework won't apply any special styling.

Dialog hash tracking improvements
Fixed a number of issues where the dialogs we not being properly tracked in the hash history and should work as expected. DIalogs are purposely not deep-linkable, but you can navigate away from them with the browser's Back button by tapping into the history stack. 

Dialog's close button text can be set through option or data attribute
The option can be configured for all dialogs by binding to the <code>mobileinit</code> event and setting the <code>$.mobile.dialog.prototype.options.closeBtnText</code> property to a string of your choosing, or you can place the data attribute <code>data-close-btn-text</code> to configure the text from your markup.

Custom select menus now work well within dialogs
Both the small, overlay style and full-page select menus work correctly within dialogs now that the hash tracking has been patched up - http://jquerymobile.com/test/docs/pages/dialog-with-select.html

Select improvements - IMPORTANT
The onChange event is now fired reliably on selects. By default, all selects now open the native browser menu picker by default for better responsiveness, performance and compatibility. To use custom menus on a specific select, just add the data-native-menu="false" attribute. Alternately, this can also programmatically set the select menu's nativeMenu configuration option to false in a callback bound to the mobileinit event to achieve the same effect. http://jquerymobile.com/test/docs/forms/forms-selects.html

Disabled buttons now styled appropriately
When a button has the disabled attribute, it will now look disabled. If you dynamically disable a button, just call the button refresh() method to have the styles applied.
 
Form target, method, action fixes and transition support
Forms with the method or action is undefined will now work without errors. Added support for the target attribute on forms (such as target="_blank"). When set, the form handler simply allows the native handling to apply. Unlike anchors however, the rel attribute is not allowed on forms. If you're purely looking to submit a single form without ajax, you can use the data-ajax="false" attribute as well. Also added support for data-transition and data-direction on form elements to allow the page transition to be controlled when a form is submitted.

Navbar improvements
Adds a fallback for navbars that have one item, so they simply fill 100% (thanks kennedyr)

Grid fixes
Empty layout grids don't collapse now, even if they don't contain any content

Collapsible fixes
Fixed event issues that prevented scrolling and/or toggled collapsibles open then closed on a single tap.

Page backgrounds now fill the height of the browser
Regardless of page content length, the page backgrounds and general page height fills the height of the browser. This was a particular issue with dialogs.

Ajax error message text is now configurable
A global option is now added for pageLoadErrorMessage (<em>string</em>, default: "Error Loading Page")

Major simplification of jqmData method
Added new methods for jqmRemoveData, and also their $-namepaced utility methods, including $.jqmHasData. Commit includes 20 new unit tests included to test compatibility with jQuery core's data methods.

Icon cleanup and new HD icons for radio and checkbox icons
We now support retina display (Hd) icons for all icons and the check/radio elements. Merged the checkbox and radio button images into the 18 and 32px icon sprites to reduce requests and pre-load these images for better responsiveness. Themes only require 6 images total (SD + HS versions of the black and white icon sprites, ajax loader and search icon). Search icon will be dropped by beta to use the sprite version to get us to five total. Updated the retina sprite CSS selector targeting to specifically apply only to the icons in the sprite, and nothing broader to no tinterfere with custom icons (thanks adammessinger)

Meta viewport tag changes - IMPORTANT
WP7 doesn't recognize dynamically injected viewport meta tags so we now recommend placing the meta tags on each page instead of using the dynamic tags included int he global config. To avoid breaking existing sites, the framework looks to see if the meta tag is in the markup and will inject one only if one isn't present. NOTE: We will be deprecating the meta inject feature (metaViewportContent) and will remove it by 1.0.


Auto-generated Back button in the header now has a configurable theme 
By default, generated back buttons match the swatch letter of the header toolbar. If you'd like to configure the back button theme swatch, you can use: <code>$.mobile.page.prototype.options.backBtnTheme = "a";</code>. If you're doing this programmatically, set this option inside the mobileinit event handler. (thanks mariozaizar)

List view anchor markup optimizations
For any list that uses complex formatting like thumbnails, text hierarchy, split buttons, etc. there is a new markup convention where we wrap the anchor around all the content in the list item (split buttons have two sibling anchors within a list item). Previously, we had many workarounds that dealt with anchor elements not filling the whole list dimension that required the framework to trigger clicks and mimic default anchor clicking when not using Ajax. Now, thanks to HTML5, we can just use simple anchors that wrap our list content so all the default link behaviors and features will work as expected. Note that you will need to update your markup before upgrading to alpha 4.

Listview cursor fixes
Read-only lists and list dividers get the default cursor now to indicate they aren't clickable.

Nested lists can handle all types of formatting 
Previously, only basic list markup would work in nested list markup but not you can use images, text hierarchy, count bubbles and all other list formatting - http://jquerymobile.com/test/docs/lists/lists-nested.html

List search filter improvements
Improved styling for search filter input on inset lists. The search filter placeholder text can now be configured by adding the data-attribute data-filter-placeholder attribute on your listview or binding to the mobileinit event and set the $.mobile.listview.prototype.options.filterPlaceholder option to a string of your choosing. (thanks Ernesto Jiménez) http://jquerymobile.com/test/#docs/lists/docs-lists.html

Free-form list images  
All images in a list item were being styled as thumbnails but now this style is only applied if image tag an immediate child of the list item or link. This fixes the problem when you want multiple images on each li element, like a 5 star rating for each element for example. Now to add multiple images you just have to put them in a div and the framework won't apply any special styling.

Dialog hash tracking improvements
Fixed a number of issues where the dialogs we not being properly tracked in the hash history and should work as expected. DIalogs are purposely not deep-linkable, but you can navigate away from them with the browser's Back button by tapping into the history stack. 

Dialog's close button text can be set through option or data attribute
The option can be configured for all dialogs by binding to the <code>mobileinit</code> event and setting the <code>$.mobile.dialog.prototype.options.closeBtnText</code> property to a string of your choosing, or you can place the data attribute <code>data-close-btn-text</code> to configure the text from your markup.

Custom select menus now work well within dialogs
Both the small, overlay style and full-page select menus work correctly within dialogs now that the hash tracking has been patched up - http://jquerymobile.com/test/docs/pages/dialog-with-select.html

Select improvements - IMPORTANT
The onChange event is now fired reliably on selects. By default, all selects now open the native browser menu picker by default for better responsiveness, performance and compatibility. To use custom menus on a specific select, just add the data-native-menu="false" attribute. Alternately, this can also programmatically set the select menu's nativeMenu configuration option to false in a callback bound to the mobileinit event to achieve the same effect. http://jquerymobile.com/test/docs/forms/forms-selects.html

Disabled buttons now styled appropriately
When a button has the disabled attribute, it will now look disabled. If you dynamically disable a button, just call the button refresh() method to have the styles applied.
 
Form target, method, action fixes and transition support
Forms with the method or action is undefined will now work without errors. Added support for the target attribute on forms (such as target="_blank"). When set, the form handler simply allows the native handling to apply. Unlike anchors however, the rel attribute is not allowed on forms. If you're purely looking to submit a single form without ajax, you can use the data-ajax="false" attribute as well. Also added support for data-transition and data-direction on form elements to allow the page transition to be controlled when a form is submitted.

Navbar improvements
Adds a fallback for navbars that have one item, so they simply fill 100% (thanks kennedyr)

Grid fixes
Empty layout grids don't collapse now, even if they don't contain any content

Collapsible fixes
Fixed event issues that prevented scrolling and/or toggled collapsibles open then closed on a single tap.

Page backgrounds now fill the height of the browser
Regardless of page content length, the page backgrounds and general page height fills the height of the browser. This was a particular issue with dialogs.

Ajax error message text is now configurable
A global option is now added for pageLoadErrorMessage (<em>string</em>, default: "Error Loading Page")

Major simplification of jqmData method
Added new methods for jqmRemoveData, and also their $-namepaced utility methods, including $.jqmHasData. Commit includes 20 new unit tests included to test compatibility with jQuery core's data methods.

Icon cleanup and new HD icons for radio and checkbox icons
We now support retina display (Hd) icons for all icons and the check/radio elements. Merged the checkbox and radio button images into the 18 and 32px icon sprites to reduce requests and pre-load these images for better responsiveness. Themes only require 6 images total (SD + HS versions of the black and white icon sprites, ajax loader and search icon). Search icon will be dropped by beta to use the sprite version to get us to five total. Updated the retina sprite CSS selector targeting to specifically apply only to the icons in the sprite, and nothing broader to no tinterfere with custom icons (thanks adammessinger)

Meta viewport tag changes - IMPORTANT
WP7 doesn't recognize dynamically injected viewport meta tags so we now recommend placing the meta tags on each page instead of using the dynamic tags included int he global config. To avoid breaking existing sites, the framework looks to see if the meta tag is in the markup and will inject one only if one isn't present. NOTE: We will be deprecating the meta inject feature (metaViewportContent) and will remove it by 1.0.









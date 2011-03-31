The jQuery Mobile team is excited to announce the release of Alpha 4. This alpha brings some important new features and a long list of bug fixes and performance tweaks. We're introducing a few global changes and want to give developers time to adjust and test these thoroughly before moving on to a Beta release. 

Here is a summary of what's new and improved in jQuery Mobile Alpha 4.

<h2>Windows Phone 7 (WP7) support</h2>
We are thrilled to announce that WP7 is now a supported platform, deeming it a solid A- experience. All core features work well on both WP7 and desktop version of IE 7,8 and 9. 

WP7's browser is fairly close to IE7 so advanced CSS features like rounded corners and drop shadows aren't supported, but the layouts and widgets all look fine within the abilities of the browser. We've added a polyfill to bring pseudo-media query support to this platform, which we plan to improve with a native media query interpretation at a later stage. We plan to support the future upgrade to an IE9-based rendering engine on WP7 later this year.

<h2>Namespaced data- attributes</h2>
To work around any HTML5 data attribute naming collisions with other frameworks or plugins, we've added an optional configuration option to allow developers to add a namespace to these attributes. We've introduced new methods <code>jqmData</code> <code>jqmRemoveData</code> and <code>jqmHasData</code> to provide a namespaced proxy to jQuery's <code>data()</code> in core. To prevent breaking all the existing jQuery Mobile sites out there, we're defaulting to an empty namespace so the current attribute conventions won't change. For example, you can continue to use the <code>data-icon</code> attribute by default, but if you choose to add a global namespace (eg. "foo"), then the attributes would look like this: <code>data-foo-icon</code>. This is similar to how jQuery handles noConflict mode: opt into adding this feature if you need it. Making this configurable is <a href="http://dev.w3.org/html5/spec/Overview.html#embedding-custom-non-visible-data-with-the-data-attributes">recommended by the W3C</a>: 

<blockquote>"library authors are also encouraged to make the exact name used in the attribute names customizable, so that libraries whose authors unknowingly picked the same name can be used on the same page, and so that multiple versions of a particular library can be used on the same page even when those versions are not mutually compatible"</blockquote>

<h2>Normalized touch/mouse event system (aka "Fastclick")</h2>
We've spent a lot of time recently trying to figure out how to ease the pain of handling touch and mouse events on mobile devices because it's a <a href="http://blogs.adobe.com/adobeandjquery/">complex problem to solve</a>. In jQuery Mobile, we're introducing a feature that allows developers to bind to a set of virtual mouse events that normalize both touch and mouse events across all the popular mobile platforms. Because platforms like Android and Blackberry fire both touch and mouse events, this system decides what type of user input is occurring, eliminates any duplicate events and fires events in the most responsive way. 

To make use of these virtual events, simply use the jQuery event methods you are already familiar with (bind, delegate, live, one) to bind to one of the following virtual mouse events and the framework takes care of all the details under the hood: `vmouseover`, `vmousedown`, `vmouseup`, `vmouseclick`, `vmouseout`. We're using the virtual click system internally on every widget in jQuery Mobile now and it's a powerful tool because it centralizes all event handling and can also be used with event delegation. We'll be refining and documenting this system as we head towards beta but wanted to get out and being tested now.


<h2>PhoneGap improvements</h2>
We've spent a lot of time trying to find way to make build building native apps easier with jQuery Mobile and have a lot of ideas in the pipeline. One common issue that cropped up with Alpha 3 was that file URLs were mysteriously breaking in PhoneGap. As it turns out, there were a number URL issues we had to address. We discovered that jQuery 1.5 broke the handling of file:// URLs. jQuery 1.5.1 fixed this but incorrectly assumed that files were XML, not HTML, so we worked around this in mobile by specifying dataType at the time we made ajax call. 

Additionally, we weren't allowing jQuery Mobile to load cross-domain JQM pages which is common in PhoneGap and other application frameworks. We've since added a configuration option `$.mobile.allowCrossDomainPages` that restricts support to pages loaded via http/https. This is because that code path also handles `mail:/tel:` and other protocols. This change allows for URLs like: `file://dir1/dir2/myPhoneGapApp.html#https://myHomeServer.com/dir1/dir2/foo`

All these PhoneGap issues are now fixed in Alpha 4 with jQuery 1.5.1. Thanks for everyone who helped us track down and debug these tricky issues.

<h2>Configurable text strings</h2>
As a first step towards making internationalization (i18n) support a bit easier, the text strings for the "loading" overlay, Ajax error message, and the search input placeholder message, auto-generated back button label, and dialog close button label are now all configurable via options. Now you can translate these messages or tweak the text to fit your needs. 

* There are [global config options](http://jquerymobile.com/test/docs/api/globalconfig.html) for `loadingMessage` (string, default: "loading"): and `pageLoadErrorMessage` (string, default: "Error Loading Page"). 

* The [search filter](http://jquerymobile.com/test/docs/lists/docs-lists.html) placeholder text can now be configured by adding the `data-filter-placeholder` attribute on your listview or binding to the `mobileinit` event and set the `$.mobile.listview.prototype.options.filterPlaceholder` option to a string (thanks Ernesto Jiménez).
 
* The text for the auto-generated Back buttons can be configured by adding the `data-back-btn-text` attribute on the page container element, or by binding to the <code>mobileinit</code> event and setting the  `$.mobile.page.prototype.options.backBtnText` property to a string. Note that the close button is set to be icon-only but event though the text isn't show on-screen, the text is still read aloud to screen readers so it's important to configure.

* The close button text for dialogs can now be configured by adding the <code>data-close-btn-text</code> attribute to the dialog's page container or by binding to the <code>mobileinit</code> event and setting the <code>$.mobile.dialog.prototype.options.closeBtnText</code> property to a string.

<h2>Automatically updating page titles for Ajax navigation</h2>
When you load the first page of a jQuery Mobile based site, then click a link or submit a form, the framework uses use Ajax to pull in the content of the requested page. Having both pages in the DOM is essential to enable the [animated page transitions](http://jquerymobile.com/test/docs/pages/docs-transitions.html) but one downside of this approach is that the page title is always that of the first page, not the subsequent page you're viewing. To remedy this, we've added a feature in A4 that automatically grabs the title of the page pulled via Ajax and changes the title attribute of the document to match. On multi-page sites, add the `data-title` attribute to each page container to manually define a title. Since we already support the browser's history stack, back button and bookmarking of these Ajax-based pages, this really helps when looking through your browsing history.


<h2>General fixes and improvements</h2>


**Auto-generated Back button in the header now has a configurable theme **
By default, generated back buttons match the swatch letter of the header toolbar. If you'd like to configure the back button theme swatch, you can use: <code>$.mobile.page.prototype.options.backBtnTheme = "a";</code>. If you're doing this programmatically, set this option inside the mobileinit event handler. (thanks mariozaizar)

**Listview cursor fixes**
Read-only lists and list dividers not are styled with the default cursor to indicate they aren't clickable.

**Nested lists can handle all types of formatting**
Previously, only basic list markup would work in nested list markup but not you can use images, text hierarchy, count bubbles and all other [list formatting](http://jquerymobile.com/test/docs/lists/lists-nested.html). 

**List search filter improvements**
Improved styling for [search filter on inset lists](http://jquerymobile.com/test/docs/lists/lists-search-inset.html) so it is more visually integrated and properly aligned. 

**Free-form list images**
All images in a list item were being styled as thumbnails but now this style is only applied if image tag an immediate child of the list item or link. This fixes the problem when you want multiple images on each li element, like a 5 star rating for each element for example. Now to add multiple images you just have to put them in a div and the framework won't apply any special styling.

**Dialog hash tracking improvements**
Fixed a number of issues where the dialogs we not being properly tracked in the hash history and should now work as expected. Dialogs are purposely not deep-linkable, but you can navigate away from them with the browser's Back button by tapping into the history stack.  

**Custom select menus now work well within dialogs**
Both the small, overlay style and full-page select menus work correctly within dialogs now that the hash tracking has been patched up - http://jquerymobile.com/test/docs/pages/dialog-with-select.html

**Select improvements**
The onChange event is now fired reliably on selects. By default, all selects now open the native browser menu picker by default for better responsiveness, performance and compatibility. 

**Disabled buttons now styled appropriately**
When a button has the disabled attribute, it will now look disabled. If you dynamically disable a button, just call the button refresh() method to have the styles applied.
 
**Form target, method, action fixes and transition support**
Forms with the method or action is undefined will now work without errors. Added support for the target attribute on forms (such as target="_blank"). When set, the form handler simply allows the native handling to apply. Unlike anchors however, the rel attribute is not allowed on forms. If you're purely looking to submit a single form without ajax, you can use the data-ajax="false" attribute as well. Also added support for data-transition and data-direction on form elements to allow the page transition to be controlled when a form is submitted.

**Navbar improvements**
Adds a fallback for navbars that have one item they simply fill 100% (thanks kennedyr)

**Fixed and persistent toolbar performance**
The fixed toolbars in jQuery Mobile dynamically re-position themselves when the page is scrolled. In A4, we've improved the scripts so these toolbars are less likely to scroll with the document or fail to re-appear in the correct position after scroll. Because many mobile browsers prevent us from re-positioning or hiding the toolbars during a scroll, these are still far from perfect but we're planning on doing a deep re-factor for beta to make these perform at their best.

**Navbar active state in persistent footers**
Navbars in [persistent footers](http://jquerymobile.com/test/docs/toolbars/footer-persist-a.html) now will correctly maintain the active state of the requested page after the page transition. As with fixed toolbars, these still need a deeper dive to smooth out transitions and performance for beta but they are much more functional now.  Note: In A4, ff you'd like an active button in your navbar to remain active when you return to it again, add a class of `ui-state-persist` in addition to `ui-btn-active`.

**Grid fixes**
Empty layout grids don't collapse now, even if they don't contain any content

**Collapsible fixes**
Fixed event issues that prevented scrolling and/or toggled collapsibles open then closed on a single tap.

**Page backgrounds now fill the height of the browser**
Regardless of page content length, the page backgrounds and general page height fills the height of the browser. This was a particular issue with dialogs.

**Major simplification of jqmData method**
Added new methods for jqmRemoveData, and also their $-namepaced utility methods, including $.jqmHasData. Commit includes 20 new unit tests included to test compatibility with jQuery core's data methods.

**Icon cleanup and new HD icons for radio and checkbox icons**
We now support retina display (Hd) icons for all icons and the check/radio elements. Merged the checkbox and radio button images into the 18 and 32px icon sprites to reduce requests and pre-load these images for better responsiveness. Themes only require 6 images total (SD + HS versions of the black and white icon sprites, ajax loader and search icon). Search icon will be dropped by beta to use the sprite version to get us to five total. Updated the retina sprite CSS selector targeting to specifically apply only to the icons in the sprite, and nothing broader to not interfere with custom icons (thanks adammessinger)







<h2>Important upgrade notes</h2>
Although we strive for backwards compatibility, there are a few potentially breaking changes to note when upgrading. The following code changes may need to be made before upgrading any existing jQuery Mobile sites and apps to Alpha 4:

<h3>New list markup conventions</h3>
In the new list markup conventions, we wrap the anchor around *all* the content in the list item ([split buttons](http://jquerymobile.com/test/docs/lists/lists-split.html) have two sibling anchors within a list item). Previously, we had a link with sibling elements which required  workarounds trigger clicks and mimic default anchor clicking when not using Ajax in order to make the whole row clickable. Now, thanks to HTML5, we can just wrap all the list content in an anchor which makes all the default link behaviors and features work as expected, no scripting needed. Simple lists that only contain a text node or link will not be affected, but any list item that contains advanced formatting like thumbnails, text hierarchy, split buttons, etc. will need to be updated.


<h3>Meta viewport tag injection deprecated</h3>

WP7 doesn't recognize dynamically injected viewport meta tags so we now recommend placing the meta tags on each page instead of using the dynamic tags injected by the `metaViewportContent` defined in the global configuration. To avoid breaking existing sites, the framework looks to see if the meta tag exists in the markup and will inject one only if one isn't present. NOTE: We are deprecating the meta inject feature and will remove it by 1.0 so please update your markup to include this meta tag now.


<h3>Native select menus, not custom menus, are now the default</h3>

The custom select menus included in jQuery Mobile are great because they allow us to create a consistent, themeable menu that can support multiple-selection, placeholder attributes and other features. The downside is that this feature adds complexity which means slower performance and more opportunities for bugs. In Alpha 2, we introduced the ability to keep the custom-styled select button that would open the native select menu when activated by adding the <code>data-nativemenu="true"</code> attribute to a select. 

In Alpha 4, we're making this the <strong>default</strong> behavior of select menus to ensure the fastest and most compatible experience out of the box. This will impact existing sites built with jQuery Mobile, so if you upgrade and want to keep the custom menus on specific select menus, just add the data-native-menu="false" attribute. Alternately, this can also programmatically set the select menu's nativeMenu configuration option to false in a callback bound to the mobileinit event to achieve the same effect. This will globally make all selects use the custom menu by default. The following must be included in the page after jQuery is loaded but before jQuery Mobile is loaded.

<h3>Active state of links in persistent footer navbars need an additional class</h3>
The active navbar button link within [persistent footers](http://jquerymobile.com/test/docs/toolbars/footer-persist-a.html)  needs an additional class of `ui-state-persist` in addition to `ui-btn-active` in order for the navbar to remain active when you navigate back to that page. Normally, the framework removes the active class on links after page transitions but in navbars we don't want this to happen because the `ui-btn-active` is added to indicate the "on" state and this class is used to trigger this exception.

<h2>Looking ahead</h2>
Our current goal is to release a beta version of jQuery Mobile by mid-April for the jQuery conference and are planning on finalizing 1.0 by the late spring timeframe. We are now feature-complete for 1.0 and will be focusing on increasing our device support to include Blackberry 5 and Symbian S60, improving performance, fixing bugs, and expanding our documentation and test coverage. 

After 1.0 is out, the project be focusing on a few major themes: tablet support, dynamic applications, expanded widget set, and tools like ThemeRoller and a Download builder. A more detailed roadmap is underway and we'll share it as we get closer to our 1.0 release.





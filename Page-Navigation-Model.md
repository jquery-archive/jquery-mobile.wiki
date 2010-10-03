jQuery Mobile is designed to work with simple page linking conventions. Essentially, link between pages as you normally would and jQuery Mobile will handle page requests in a single-page-app model using Ajax, when possible (and when not possible (such as a non-same-domain url), or if specified using certain attributes on the link, it'll use a normal http request).

The goal of this model is that links and bookmarks will "just work" without having to do any special configuration.

That said, here's what's going on internally.

All navigation within jQuery mobile is based on changes in location.hash, and whenever possible, new page requests are made via Ajax, with smooth transitions between them.

Hash values are always normalized as full paths relative to the URL of the first real page visited.  The hash is always maintained as a valid URL, so any "page" in jQuery mobile can be bookmarked or referenced in a link.

In general, hash changes are created whenever a link is clicked  in jQuery mobile. Once clicked, jQuery mobile will make sure the link is referencing a local URL, and if so, it'll prevent the link's default click behavior from occurring, and set the location.hash to the value of the link's href attribute. However, before it can set the hash value, jQuery mobile must apply logic to convert a relative path into a full absolute path from the page that was initially loaded, because all Ajax requests are made relative to that initial page.

When a hash change occurs (and also when the first page loads), the hashchange event handler will run and check if the hash references an ID of an element already in the DOM, and if not, it will make an ajax request for the url referenced in the hash.  When the Ajax request is complete, the response is filtered to a subset of its content (a child element with a data-role attribute equal to "page"), and that element is then given an ID attribute equal to its hash path and inserted into the DOM.

Before showing the new page, the <base> HTML tag is updated to match the newly loaded page's path, so that any assets (css,images,js,etc) referenced on that page will be requested from a proper path.

Once the referenced page is present in the DOM, the changePage function is used to transition between the current active page and the page referenced in the hash. Page transitions happen through adding and removing classes that apply CSS animations. For example, in a slide-left transition, the exiting page is given the classes "slideleft" and "out", and the entering page is given the classes "slideleft" and "in", as well as a class of "ui-page-active" to mark it as the new "active" page being viewed. When the animation is complete, the "in" and "out" classes are removed, and the exited page loses its "ui-page-active" class.


To document:
- how sub-pages are linked (such as globalnav, nested list views)

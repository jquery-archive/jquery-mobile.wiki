### Breaking Changes
* **Still in branch**: `$.mobile.pageLoading( done )` renamed to `$.mobile.showPageLoadingMsg()` and `$.mobile.hidePageLoadingMsg()`.  Status: **Currently a breaking change, to be forwarded & deprecated over one release cycle**.  This is [[Issue #1666|https://github.com/jquery/jquery-mobile/issues/1666]].

* ajaxFormsEnabled and ajaxLinksEnabled are now gone (they were deprecated for a release or two). Use ajaxEnabled to globally set auto-ajax handling.

* **Still in branch**: **$.mobile.changePage() has a new signature**: `$.mobile.changePage( to, [ { ... options ... } )`.  This is currently a **breaking change**. Some options are presented in [[issue #1667|https://github.com/jquery/jquery-mobile/issues/1667]].

### Deprecations
* List here.

### Take Note!
* **Auto back button additions to toolbar are now off by default**. To turn auto backbuttons on, you can set the page plugin's autoBackBtn option to true per page, or globally via its configuration prototype. You can also use the data-auto-back-btn attribute on a page div.

* **Removed the dynamically-appended viewport Meta tag**. Thish was deprecated in Alpha 4, and scheduled for removal in beta. jQM users  must provide their own meta viewport tag in the head of jQM page markup.

* `$.mobile.defaultTransition` is now renamed to `$.mobile.defaultPageTransition` and `$.mobile.defaultDialogTransition`.  This is **likely not a breaking change** since the old configuration property, `$.mobile.defaultTransition`, will just be ignored.  


This **temporary wiki page** serves for scratch notes related to two issues: 

* **Issue 1554**: [[Implement `data-cache=false` attribute on pages|https://github.com/jquery/jquery-mobile/issues/1554]].

* **Issue 1555**: [[Implement a global system to control DOM size|https://github.com/jquery/jquery-mobile/issues/1555]].

Both of these involve **removing jQuery Mobile pages from the DOM**.  Here's the plan.

**Step 1**: Create a stand-alone function named `$.mobile.removePage()` packaged in `jquery.mobile.navigation.js` along with unit tests packaged with the navigation unit tests.

**Step 2**: Call `$.mobile.removePage()` automatically when `data-cache=false` pages hide to satisfy [[Issue 1554|https://github.com/jquery/jquery-mobile/issues/1554]].

**Step 3**: Call `$.mobile.removePage()` in a page-cleanup iterator to satisfy [[Issue 1555|https://github.com/jquery/jquery-mobile/issues/1555]].
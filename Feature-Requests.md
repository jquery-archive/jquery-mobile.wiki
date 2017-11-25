As the project moves forward, feature pull requests will be recorded here for future consideration / inclusion. 

### Format
* Feature identification / description - github user handle

## collapsible
* On a collapsible set with content long enough to require scrolling, when you click another collapsible header, it expands in-place, where it should scroll to the top of the new content. Example: in iOS, I have a collapsible set with several headers and each one is a little lengthy. When I scroll to the bottom of one and expand the next section, instead of the browser scrolling up to start at the beginning of the expanded content, the scroll position stays put and I see the middle of the new content. - zephster
* [content formatting like listviews in collapsible headers] (https://github.com/jquery/jquery-mobile/issues/4626) - vpxavier
* [Animation and data-iconpos](https://github.com/jquery/jquery-mobile/pull/2611) - ducas
* [Collapsible transitions](https://github.com/jquery/jquery-mobile/issues/2753) - jimdoescode
* [Collapsible content transitions](https://github.com/jquery/jquery-mobile/issues/4702) - jasajona
* [Adding Multiple Header Title for Collapsible Widget](https://github.com/jquery/jquery-mobile/issues/4751) - Sathis
* [add active-state on clicked collapsibles or fade out ui-focus in collapsible-sets](https://github.com/jquery/jquery-mobile/issues/4864) - frequent

## events
* [Swipeup and Swipedown](https://github.com/jquery/jquery-mobile/issues/1669) - VTWoods
* [mouseleave touch equivalent](https://github.com/jquery/jquery-mobile/issues/2901) - michaelgwood
* [hoverDelay should depend on element (scrollable or not)](https://github.com/jquery/jquery-mobile/issues/5464) - jhogervorst

## icon (css sprites)
* [telephone icon for css sprites](https://github.com/jquery/jquery-mobile/issues/1377) - phillpafford
* [pencil icon for css sprites](https://github.com/jquery/jquery-mobile/issues/2549) - bernesto
* map and directions icons for css sprites - istrasoft
* [Cross platform "Share This" icon](https://github.com/jquery/jquery-mobile/issues/6462) - salamanders

## icon download builder 
* custom icon-css-sprite and corresponding JQM.css - maybe as part of the download builder - frequent
* user selects icons and downloads custom sprite along with modified JQM.css - frequent
* [JQM could offer, say 500 icons (maybe also let users submit some :-), and users can pick what they need](https://github.com/jquery/jquery-mobile/issues/4147) - frequent

## header/footer toolbars
* [setting to allow you to specify that you want the navbar buttons to toggle](https://github.com/jquery/jquery-mobile/issues/4059#issuecomment-5213698) - @godspeedelbow
* [setting to allow you to specify that you always want the header and footer](https://github.com/jquery/jquery-mobile/pull/1783) - @csaunders
* [fixed toolbars inside .content-primary and .content-secondary](https://github.com/jquery/jquery-mobile/issues/2501) - frequent
* [Add option to enable/disable URL bar hiding](https://github.com/jquery/jquery-mobile/issues/1903) - @benoitletondor 
* [Static Navigation while page content changes](http://jsfiddle.net/UPZrs/6/) - @phillpafford
* [Multipage footer](https://github.com/jquery/jquery-mobile/issues/3569) - @eccenux
* Allow multiple buttons on same side of header title with a data- attribute switch, like action buttons in Android 4.x ICS

## buttons
* [button-free style for toolbars](https://github.com/jquery/jquery-mobile/issues/issue/174) - toddparker 
* [button styled as collapsible](https://github.com/jquery/jquery-mobile/issues/1035) - timtucker
* [Active state for all buttons regardless markup](https://github.com/jquery/jquery-mobile/issues/5009) - kvedananda

## controlGroup
* [refresh control groups](https://github.com/jquery/jquery-mobile/pull/1043) - stomlinson - refresh allows for alteration with js while maintaining the styling
* [header and footer support](https://github.com/jquery/jquery-mobile/pull/762) - dcousineau - support for control groups in the headers and footers.
* [controlgroup horizontal/vertical switcher](https://github.com/jquery/jquery-mobile/issues/1574) - frequent

## core
* [Add automation testing support (New approach)](https://github.com/jquery/jquery-mobile/issues/7241) - lastboy
* [Right-to-Left reading order](https://github.com/jquery/jquery-mobile/issues/5167) - uqpik
* [Add DNS Pre-fetch to Template](https://github.com/jquery/jquery-mobile/issues/1679) - codeviking
* [Provide $.Deferred in $.mobile.changePage as well](https://github.com/jquery/jquery-mobile/issues/2098) - h-andreas
* [Provide contentType argument in $.mobile.changePage if using the data argument](https://github.com/jquery/jquery-mobile/issues/5296) - aristotelos
* [Version constant](https://github.com/jquery/jquery-mobile/issues/1611) - ilogik 
* [$.mobile.autoInitialize](https://github.com/jquery/jquery-mobile/pull/956) - toreym - defer page initialization until invoked
* [Add version check and exception for jQuery version ](https://github.com/jquery/jquery-mobile/issues/issue/565) - umbrae 
* Ability to enhance a subset of HTML automatically [sdhull](https://github.com/jquery/jquery-mobile/issues/1799) and [arsduo ](https://github.com/jquery/jquery-mobile/pull/1732)
  
  **Note:** I believe we've satisfied this feature request
* [Provide a user friendly method to set global options
](https://github.com/jquery/jquery-mobile/issues/1880) - gseguin 
* [Allow execution of script in header on pageLoad](https://github.com/jquery/jquery-mobile/issues/2693)
* [Refresh an arbitrary collection of existing nodes that need updating](https://github.com/jquery/jquery-mobile/issues/3035)
* [Custom element-structure/styled loader](https://github.com/jquery/jquery-mobile/issues/3103)
* [Handle data-prefetch=false, etc](https://github.com/jquery/jquery-mobile/issues/3263) - @ehrlicp
* [Allow dynamic "reloadPage" settings for external url](https://github.com/jquery/jquery-mobile/issues/3559) - drazzib
* [Allow empty activeBtnClass setting](https://github.com/jquery/jquery-mobile/issues/4811) - TomVanEnckevort
* [allow to set page to domCache: true after pagecreate event](https://github.com/jquery/jquery-mobile/issues/4052) - pandavault
* [Check for links with a #href_segment at the end and change transition based on it.](https://github.com/jquery/jquery-mobile/issues/5282) - Marnix_IxD
* [Allow jQuery mobile to define context document](https://github.com/jquery/jquery-mobile/issues/7440)

## loader
* [Modal loading message, prevent interaction with page](https://github.com/jquery/jquery-mobile/issues/2036) - SamuelKC 
* [Loading Overlay](https://github.com/jquery/jquery-mobile/issues/4789) - blowsie
* [Don't show loader on devices with fast connection (desktop)](https://github.com/jquery/jquery-mobile/issues/6165) - jhogervorst
* [Use SMIL animated svg ajax loader](https://github.com/jquery/jquery-mobile/issues/7018)

## form elements (general)
* Consider creating a more compact form style like the iOS preferences panel. Many people have tried to add form elements to listviews to accomplish this effect but that causes a lot of issue because lists are only intended for link list navigation and can really cause formatting and click/tap issues with form elements.
* [ Added an autodivide option to Listview ](https://github.com/jquery/jquery-mobile/pull/2466)
* [ Checked list ](https://github.com/jquery/jquery-mobile/issues/1849) - kurteknikk 
* [Added key/value pair display to listview.](https://github.com/jquery/jquery-mobile/pull/2230)
* [Add a listview itemApply hook](https://github.com/jquery/jquery-mobile/pull/2442)
* [Added multilevel list-dividers ](https://github.com/jquery/jquery-mobile/pull/2483)
* [Feature Request: Allow radios in horizontal controlgroup to have icons.](https://github.com/jquery/jquery-mobile/pull/2434)
* [ Input onchange ajax submission ](https://github.com/jquery/jquery-mobile/issues/988) - kurteknikk 
* [ Need for html text as value in form ](https://github.com/jquery/jquery-mobile/issues/945) - kurteknikk 
* [Checkbox with data-iconpos="notext"](https://github.com/jquery/jquery-mobile/issues/3246) - frequent
* [Theme-related data attributes on all form elements](https://github.com/jquery/jquery-mobile/issues/2713) - matthewleon
* [Allow form-based refreshes](https://github.com/jquery/jquery-mobile/issues/3378) - jmacdonald
* [Ability to use data-mini by default or on an entire container](https://github.com/jquery/jquery-mobile/issues/4166#issuecomment-5273131) - cpatik
* [Make it possible to have a link inside checkbox label](https://github.com/jquery/jquery-mobile/issues/3595) - pclinger
* [Auto switch between horizontal and vertical layout](https://github.com/jquery/jquery-mobile/issues/5046#issuecomment-8757179)
* [Decimals in sliders] (https://github.com/jquery/jquery-mobile/issues/5074)
* [Treeview with checkboxes] (https://github.com/jquery/jquery-mobile/issues/5604)
* [Self Identifying widget] (https://github.com/jquery/jquery-mobile/issues/5729)

## form elements (specific)
* [Need to style file upload in form](https://github.com/jquery/jquery-mobile/issues/2426) - kurteknikk 

## dialog
* [Clicking outside of dialog dismisses it](https://github.com/jquery/jquery-mobile/issues/3107)
* [Support transparent dialog backgrounds](https://github.com/jquery/jquery-mobile/pull/2380)
* [Dialog's parent page shouldn't be removed when dialog is open](https://github.com/jquery/jquery-mobile/issues/2558) - kurteknikk

## popup
* ✓ [Popups can not be defined outside the page they're used in](https://github.com/jquery/jquery-mobile/issues/4565) - AlexHowansky
* [Popup doesn't take into account positionTo on resize](https://github.com/jquery/jquery-mobile/issues/4905) - DzenisevichK
* ✓ [Prevent popup from closing when you click outside popup](https://github.com/jquery/jquery-mobile/issues/4727) - arschmitz
* [fallback alert/confirm on popups](https://github.com/jquery/jquery-mobile/issues/4649) - frequent
* [limit scroll while popup is open](https://github.com/jquery/jquery-mobile/issues/5070) - damiantaylor
* [Creating a possibility to have horizontal forms in popups](https://github.com/jquery/jquery-mobile/issues/5946)
* [Add an 'afterposition' event to popup](https://github.com/jquery/jquery-mobile/issues/8053) - jodator

## navbar
* [ Add submenu for data-role="navbar"] (https://github.com/jquery/jquery-mobile/issues/1582) -Sumeruter
* [ Add support for "pageable" navbar buttons/links ] (https://github.com/jquery/jquery-mobile/issues/1677) - begmandev
* [Add support for native select menus in navbars] (https://github.com/jquery/jquery-mobile/issues/2657#issuecomment-2348573) - topa
* [Add additional columns](https://github.com/jquery/jquery-mobile/issues/4567) - PhilipK-ca

## listview

* [Pagination] (https://github.com/jquery/jquery-mobile/issues/6314) - coderDem
* [Checkbox option in 'Formatted content' list] (https://github.com/jquery/jquery-mobile/issues/5274) - Dallas187
* [Tile layout for list items] (https://github.com/jquery/jquery-mobile/issues/4956) - vpxavier
* [Automatically create alphabetical list item group headings](https://github.com/jquery/jquery-mobile/pull/2851) - townxelliot
* [Allow filtering based on headings](https://github.com/jquery/jquery-mobile/pull/1139#issuecomment-2526150) - mahesh2000
* [Unstyled lists in existing listview](https://github.com/jquery/jquery-mobile/issues/2608) - dcherman - Allow native list html within existing listviews
* [data-role=subpage](https://github.com/jquery/jquery-mobile/pull/512) - medovob - allow arbitrary nested content in list views
* [animations](https://github.com/jquery/jquery-mobile/pull/675) - grandecomplex - add animations to listviews
* [Touch-drag to re-order lists](https://github.com/jquery/jquery-mobile/issues/issue/271) - dlaidlaw 
* [Nested lists behave like accordions](https://github.com/jquery/jquery-mobile/issues/issue/958) - stoneface 
* [Expandable tree-like style for nested lists](https://github.com/jquery/jquery-mobile/issues/1111) - mojoaxel - for displaying nested lists not on sub pages, but on one single page by dropping down/inserting the sub elements below the parent list element
* [aside element in place of class](https://github.com/jquery/jquery-mobile/pull/1062) - mohearn - asides are denoted by the class `ul-li-aside` where as use of the new element introduced in html5 would be nice.
* [bubble counts and other formatting in nested lists](https://github.com/jquery/jquery-mobile/issues/938) - mymajors-com - seemed like one of the best uses for the bubble counts to show how many items would appear next in each section of a nested list.
* [Customize the filtering algorithm](https://github.com/jquery/jquery-mobile/issues/1921) - project707 - Allow for listview filtering options like the ability to skip or group/wildcard match on special characters. Wouldn't hurt to provide programmatic ways to override the current filtering algorithm completely.
* [Allow for updates to the list markup after filtering](https://github.com/jquery/jquery-mobile/issues/2486) - such as updating the count on a listview header.
* [make listview refresh method update existing LIs too](https://github.com/jquery/jquery-mobile/pull/1394) Note that this pull does not fix this issue entirely, but it introduced the request.
* [Filter by term](https://github.com/jquery/jquery-mobile/issues/2092) - project707 - rather than filtering once on a single string per `<li>` there should be an option to filter based on terms within the string (eliminating the need for full matches or exact order). This is easy enough to accomplish, but it might be best as an optional functionality due to increased overhead.
* [jquery.mobile.listview.js Line 308 is an extensibility killer](https://github.com/jquery/jquery-mobile/issues/1143) - stevenblack
* [Suggestion #2: jquery.mobile.listview.js#L229](https://github.com/jquery/jquery-mobile/issues/1502) - stevenblack
* [trigger events when listview filter starts/stops](https://github.com/jquery/jquery-mobile/issues/3163)
* [Make it possible to set iconpos="left" on list items](https://github.com/jquery/jquery-mobile/pull/3157)
* [Option to configure default icon for listview](https://github.com/jquery/jquery-mobile/issues/4570) - stevegrove
* [Support arbitrary filtering via exposing a method filtering items based on a callback](https://github.com/jquery/jquery-mobile/issues/5930) 
* [Allow split "button" radio and checkbox](https://github.com/jquery/jquery-mobile/issues/7557) - frequent

## navigation
* [Pull down to refresh / Pull up to load more](https://github.com/jquery/jquery-mobile/issues/5479)
* [changePage does not honor a 303 redirection](https://github.com/jquery/jquery-mobile/pull/2427) - @alangrafu - demo may be sufficient - see comment by @gabrielschulhof right before the issue was first closed
* [prevent the hiding of the load message after page transition](https://github.com/jquery/jquery-mobile/pull/4156) - @kovrov
* [boolean data attributes false](https://github.com/jquery/jquery-mobile/pull/3286) - @pehrlich
* [rewrite base setting](https://github.com/jquery/jquery-mobile/pull/2539) - @ArakTaiRoth
* [Change page return value](https://github.com/jquery/jquery-mobile/issues/3409)
* [Allow first page to be deleted when Dom caching is disabled](https://github.com/jquery/jquery-mobile/issues/3249) - @itechnology
* [Handle JSON responses](https://github.com/jquery/jquery-mobile/issues/3212) - @ehrlicp
* [Load root page as dialog](https://github.com/jquery/jquery-mobile/issues/2648) - haddnin
* [Default Back button with no text](https://github.com/jquery/jquery-mobile/issues/1744) - StingerID4 
* [$.mobile.changePage with safeguards](https://github.com/jquery/jquery-mobile/issues/2407) - mdhari 
* [$.mobile.pushStateNavigate](https://github.com/jquery/jquery-mobile/pull/974) - yappo - allow the user to toggle pushstate navigation support
* [better management of $.mobile.loadPage.defaults and how they appear on requests and subsequently in the hash display url and data-url attributes](https://github.com/jquery/jquery-mobile/issues/1918) - metalculus84
* [Opera transitions](https://github.com/jquery/jquery-mobile/issues/1883) - paulirish  
* [Parameters for pages](https://github.com/jquery/jquery-mobile/issues/issue/471) - tiegs 
* [Add multiple pages at once](https://github.com/jquery/jquery-mobile/issues/issue/549) - [+1](https://github.com/jquery/jquery-mobile/issues/1995) - morinel 
* [Customized ajax calls](https://github.com/jquery/jquery-mobile/issues/1183) - filip26 
* [Loading and error functions](https://github.com/jquery/jquery-mobile/issues/950) - kurteknikk 
[+1](https://github.com/jquery/jquery-mobile/pull/1158) - martinkou 
* [navigating within iframes workaround](https://github.com/jquery/jquery-mobile/issues/560) - scottbw
* [Page cache management](https://github.com/jquery/jquery-mobile/issues/1471) - metalculus84 
* [Transition override by Web Server](https://github.com/jquery/jquery-mobile/issues/1590) - tenor
* [Better Redirect Support](https://github.com/jquery/jquery-mobile/issues/591) - metalculus84
* [Option to custom focus](https://github.com/jquery/jquery-mobile/issues/1909) - metalculus84
* [Event after the loading popup is visible](https://github.com/jquery/jquery-mobile/issues/2185) - v3n3
* [Event before the page is loaded](https://github.com/jquery/jquery-mobile/issues/2186) - v3n3
* [Event after the page is loaded](https://github.com/jquery/jquery-mobile/issues/2187) - v3n3
* [Event when the page fails loading](https://github.com/jquery/jquery-mobile/issues/2189) - v3n3
* [Provide attribute to specify no hash change for links](https://github.com/jquery/jquery-mobile/issues/1577) - begmandev
* [Event when the page fails loading](https://github.com/jquery/jquery-mobile/issues/2189) - v3n3
* [Consider re-naming pageLoading() parameters](https://github.com/jquery/jquery-mobile/issues/1389) - jscheel 
* [Event when the page is removed from the dom](https://github.com/jquery/jquery-mobile/issues/2537#issuecomment-2204254) - kurteknikk
* [Vertical and horizontal slide transitions are too different to have the same name](https://github.com/jquery/jquery-mobile/issues/2497)
* add a global option to either label JQM-links with _data-rel="internal"_ or non-JQM links with _data-rel="external"_ so reworking a site with 100.000 external links and 5 JQM links is easier - frequent
* [Add attribute: data-direction="forward"](https://github.com/jquery/jquery-mobile/issues/3077#issuecomment-2769668)
* [Avoid javascript sources being loaded if already previously fetched](https://github.com/jquery/jquery-mobile/issues/3649) - @tilt2k
* [New page should reset the zoom level](https://github.com/jquery/jquery-mobile/issues/4074) - hainesca
* [Re-split ajaxEnabled into ajaxLinksEnabled and ajaxFormsEnabled](https://github.com/jquery/jquery-mobile/issues/2250) - Kin
* [Back Button Behavior When No History Available](https://github.com/jquery/jquery-mobile/issues/4732) - triwav
* [It should be possible to disable history](https://github.com/jquery/jquery-mobile/issues/5465) - jhogervorst

## select
* [filterable select dialog](https://github.com/jquery/jquery-mobile/issues/issue/758) - naton - This may be a performance issue, but is a good idea.  [An implementation trial for same feature request](https://github.com/jquery/jquery-mobile/issues/2304) - aliok ([also here](https://github.com/jquery/jquery-mobile/issues/3571)) - X-O ([related](https://github.com/jquery/jquery-mobile/issues/6282))
* [horizontal alignment for multiple select menus](https://github.com/jquery/jquery-mobile/issues/issue/770) - psmiley - Perhaps look at extending the controlgroup mechanism for this
* [change transition for selectmenu](https://github.com/jquery/jquery-mobile/issues/2018) - eugenb1
* [SelectMenu: data-item-theme](https://github.com/jquery/jquery-mobile/pull/2321) - eugenb1
* [suggestion: standard width for < select > field](https://github.com/jquery/jquery-mobile/issues/1518) - frequent
* [Non-Native Select-menu, select all/none button](https://github.com/jquery/jquery-mobile/issues/3570) - eugenb1
* [Support native multiple selectmenu](https://github.com/jquery/jquery-mobile/issues/3946) - corradolab
* [Support data-filter for Non-Native Select-menu](https://github.com/jquery/jquery-mobile/issues/5522) - poonkave

## slider
* [input range step support](https://github.com/jquery/jquery-mobile/pull/620) - a2ikm - slider step-wise movement
* [step values < 1](https://github.com/jquery/jquery-mobile/pull/963) - mcculloughsean
* [add min/max fill](https://github.com/jquery/jquery-mobile/issues/issue/154) - toddparker
* [Slider: Allow two handles on a slider-bar](https://github.com/jquery/jquery-mobile/pull/2401)
* [Slider: add "onRelease" event](https://github.com/jquery/jquery-mobile/issues/1589)
* [Slider: options/enhancements to avoid accidental touch in compact UIs](https://github.com/jquery/jquery-mobile/issues/4067)
* [prevent accidental slider clicks on page scroll](https://github.com/jquery/jquery-mobile/issues/4615)
* [Rangeslider: Max value between dual sliders](https://github.com/jquery/jquery-mobile/issues/6391) - jeffkevin
* [Slider should allow vertical orientation](https://github.com/jquery/jquery-mobile/issues/6912)

## text input
* [controlgroup styling of vertically grouped text inputs](https://github.com/jquery/jquery-mobile/issues/1031) - codeconsole - like the iOS site login overlay
* [textarea autogrow isn't variable](https://github.com/jquery/jquery-mobile/issues/3298) - I want to be able to alter the size of the font in a text area and it have the same effect.
* [data-corners="false" specifyable on input elements](https://github.com/jquery/jquery-mobile/issues/4764) - frequent
* [Clear button option for text inputs](https://github.com/jquery/jquery-mobile/issues/1834) - adickson
* [Add "clearField" event when clearing input type="search"](https://github.com/jquery/jquery-mobile/issues/4683) - commadelimited
* [additional clear-button options](https://github.com/jquery/jquery-mobile/issues/5774) - ray007
* [Custom Icon support for Clear input button in text inputs](https://github.com/jquery/jquery-mobile/issues/5895) - marcus30

## labels
* data-label="label for element" (the ability to generate labels on the fly instead of hard coding them) Use case: I use placeholders instead of labels on smaller devices and labels on larger devices

## scrollview
* [scrollview - new option - innerHeight](https://github.com/jquery/jquery-mobile/issues/1345) - mattsahr
* [linked scrollviews](https://github.com/jquery/jquery-mobile/pull/3070) - AlexVangelov

## theme system
* [Icons based on CSS](https://github.com/jquery/jquery-mobile/issues/issue/43) - toddparker 
* [Add selected jQuery-UI layout helper-classes](https://github.com/jquery/jquery-mobile/issues/1638) - stevenblack 
* Avoid hard coding theme names in JS. Always use theme options we can easily override. IE: too much "a" or "c" themes in the JS code ! - efusien

## layout grids
* [Grid reflow](https://github.com/jquery/jquery-mobile/issues/3952) - Trott 
* [multi column layout with tablet devices](https://github.com/jquery/jquery-mobile/issues/3855) - abhisec
* [Search filter for layout grids](https://github.com/jquery/jquery-mobile/issues/4646) - etlolap
* [GridView: grouping some cols] (https://github.com/jquery/jquery-mobile/issues/5168) - jroche

## new widgets
* [Header and Footer menu left and right scroll like UberTwitter App](https://github.com/jquery/jquery-mobile/issues/4837) - bertho212
* Datepicker
* [growl-style notification messages](https://github.com/jquery/jquery-mobile/issues/issue/499) - sunkencity (also here: https://github.com/jquery/jquery-mobile/pull/1122 )
* [window shade type pattern](https://github.com/jquery/jquery-mobile/issues/issue/76) - jblas 
* [add autocomplete from UI](https://github.com/jquery/jquery-mobile/issues/issue/298) - valkum 
* [draggable element](https://github.com/jquery/jquery-mobile/issues/issue/630) - alx 
* [swipe carousel](https://github.com/jquery/jquery-mobile/issues/issue/296) - victorhooi 
* [custom momentum scrolling](https://github.com/jquery/jquery-mobile/issues#issue/411) - dasch 
* [photo viewer](https://github.com/jquery/jquery-mobile/issues/1167) - greenido
* [scrolling segmented controls] (https://github.com/jquery/jquery-mobile/issues/1218) - phillpafford
* [themed modal overlay] (https://github.com/jquery/jquery-mobile/issues/1012) - jamesNK
* [signature ability with touch] (https://github.com/jquery/jquery-mobile/issues/1255) - phillpafford
* [Add to Homescreen mobile Popup/Notification/Bubble] (http://code.google.com/p/mobile-bookmark-bubble/) - phillpafford
* [Table / grid, basic jqm look & feel, or possibly with sorting/paging] (http://jsfiddle.net/Be6UM/) - digbyk
* [Treeview with checkboxes](https://github.com/jquery/jquery-mobile/issues/5604) - mikael-duus

## build scripts
* [Create a nightly JS file for easy testing](https://github.com/jquery/jquery-mobile/issues/602) - Done - kurteknikk 
* [Add a compilation feature in Makefile to check for jQuery version](https://github.com/jquery/jquery-mobile/issues/issue/431) - bgrande 
* [Make should build into a directory](https://github.com/jquery/jquery-mobile/issues#issue/1177) - Done - eddiemonge 
* Access to resetActivePageHeight() 

## Panels
* [Floating Panels/ Fixed Panels](https://github.com/jquery/jquery-mobile/issues/5741) - poonkave
* [Panel slide drag and snap back](https://github.com/jquery/jquery-mobile/issues/5876) - renatosousafilho
* [Provide scrolling withing Panels](https://github.com/jquery/jquery-mobile/issues/6156) - gzunino
* [Sticky footer inside Panels] (https://github.com/jquery/jquery-mobile/issues/6285)
* [Show left and right panels simultaneously](https://github.com/jquery/jquery-mobile/issues/7704)
* [Easily define left and right panel width](https://github.com/jquery/jquery-mobile/issues/8602) 

## table widget
* [Column-Toggle Table Widget: hide the columnBtn](https://github.com/jquery/jquery-mobile/issues/5915) - GavoteLtd

## Filterable widget
* [Filterable option to hide parent divs](https://github.com/jquery/jquery-mobile/issues/6387) - BubbaJoDog
* [Add a data-no-filter attribute](https://github.com/jquery/jquery-mobile/issues/8184) - carsonip

## Page
* [move resetActivePageHeight() to page widget and trigger "pageresize" event](https://github.com/jquery/jquery-mobile/issues/7386#issuecomment-42935170) - DzenisevichK

## Hover zone
* ability to change the "collision" of a hover, relative to the element, for example, you could make it 3 pixels larger or 8 pixels smaller. This will allow developers to create more "user-friendly" hovering.  - ferrat1
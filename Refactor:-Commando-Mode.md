_**Commando Mode**_ is a proposed mode of jQuery Mobile processing that minimizes DOM manipulation and JavaScript processing for clients that, in any event, don't support what we're adding. 

**BACKGROUND**: [Issue 1276: Opera Mini Page ScrollTo issues - blank &amp; cut off pages](https://github.com/jquery/jquery-mobile/issues/1276#issuecomment-1113071 "Opera Mini Page ScrollTo issues - blank &amp; cut off pages") and, in particular, [the notes in this comment](https://github.com/jquery/jquery-mobile/issues/1276#issuecomment-1113071).

**THIS IS JUST A HUNCH**: that Opera Mini servers cut-off JavaScript processing after 1 or 2 seconds _(citation needed)_ so blank pages on Opera Mini may be due to abrupt arbitrary termination of processing.

----
Assuming truth to this, here are areas where we could radically trim execution processing for browsers like Opera Mini by limiting what we do within the DOM in this context.

* Transitions -- not supported by Opera Mini anyway -- in `jquery.mobile.navigation.js` and `jquery.mobile.transition.js`.
* Much list, page, and control markup -- not supported by Opera Mini anyway -- in 
    * `jquery.mobile.page.js`
    * `jquery.mobile.list*.js`
    * `jquery.mobile.buttonMarkup.js`
    * Others?


One way to look at this is: it might be good to have access to **different markup strategies based on execution context**.  IOW, the [http://www.vico.org/pages/PatronsDisseny/Pattern%20Strategy/index.html](Strategy), or a Strategy-like design; TL;DR: at runtime, pick from available interchangeable markup generating implementations.
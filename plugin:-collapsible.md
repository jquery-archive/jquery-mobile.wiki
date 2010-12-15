Need to document...


# Events

Collapsible elements trigger a *collapse* and *expand* event on the div.

```<div id="collapsible-element" data-role="collapsible />```

```$('#collapsible-element').bind('collapse', function(){ /* COLLAPSED */ });
    
    $('#collapsible-element').bind('expand', function() { /* EXPANDED */ });```
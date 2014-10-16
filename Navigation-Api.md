jQuery Mobile Navigation API

Current Goals:
* Separate out transitions into their own module
* Switch to js based transitions
* Make it possible to have non linkable history entries 
* Add navigation hooks for widgets
  - click handler calls ```$( link.attr( "href" )[ link.attr( "data-rel" ) ]( "open" );``` when handling an anchor that has ```data-rel="widgetname"```
* Separate push state and hash change
* Simplify and review api
* Add support for multiple page containers 
* Create separate auto enhancement module
* fall back to standard hash handling if you fail to find the internal widget to ```open()``` (comply with spec)
* Separate out click handler
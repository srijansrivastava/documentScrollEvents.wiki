Welcome to the documentScrollEvents wiki!

You just need to include the js file named scrollEvents.js and you can start adding callbacks to the various scroll events on document.


For example 

`scrollEvents.init();`

`scrollEvents.registerEvents('scrollStopped', function(){`
            `console.log("Hey there, scrolling has stopped");`
        `});`

Events that are being can be used in the example above are:
* 1. scroll
* 2. scrollToTop
* 3. scrollToBottom
* 4. scrollStarted
* 5. scrollStopped
* 6. scrollToTopStarted
* 7. scrollToBottomStarted

Events scrollToTopStopped and scrollToBottomStopped are not provided as they are no different from `scrollStopped`
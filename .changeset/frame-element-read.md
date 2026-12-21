---
'compute-scroll-into-view': patch
---

Only read `frameElement` for the root element, so a cross-origin iframe doesn't log an error in Safari

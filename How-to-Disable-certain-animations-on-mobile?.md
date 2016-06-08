Really useful tip by [@daroost](https://github.com/anijs/anijs/issues/62).

**Here is the way to use the before function call to disable mobile**

//Obtaining  the default helper
var AniJSDefaultHelper = AniJS.getHelper();

```
/**
 * Creating a testing width before function for mobile
 * @method disableMobile
 * @param {} e
 * @param {} animationContext
 * @return
 */

AniJSDefaultHelper.disableMobile = function(e, animationContext) {
    if ($(window).width() < 480) {
      AniJS.purge(e.target.nodeName);
    }
} 
```

and after that in your html
`data-anijs="if:something,do:action,to:element,before:disableMobile"`
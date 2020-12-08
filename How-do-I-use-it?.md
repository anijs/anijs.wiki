#### 1. **Include the anijs library:**

 ```html
 <script src="anijs-min.js"></script>
 ```

#### 2. **Include an auxiliary stylesheet with the animations you need:**

For example in our case:

```html
<link rel="stylesheet" href="animate.css">
```

#### 3. Play with the data-anijs attribute:
```html
<p data-anijs="if: click, on:h1, do: pulse animated, to:h2"></p>
```
Check out the [example](http://codepen.io/darielnoel/pen/trnzk?editors=100) 

-----------------------

<h3>Lets take a closer look...</h3>

First, you must decide: **What do I want my page to do?**

Start by defining:

 * Which ***Event*** you want to capture, interact or respond to.

 * Which ***Html Elements*** you need to modify or animate.

 * Which ***Actions or Animations*** you want those elements to perform.

With those elements defined, you can **write an anijs sentence?**

You can write an anijs sentence by filling in those previously defined elements below:

 **If:** <u>*Event (click, scroll, mouseover, etc.)*</u>, **On:** <u>*Html element (css selector)*</u>, **Do:** <u>*Actions or Animations (rotate, scale, wobble, etc.)*</u>, **To:** <u>*Html element to modify*</u>

Finally copy the sentence into the `data-anijs` attribute of an html element, as in the example below:

```html
<p data-anijs="if: click, on:h1, do: pulse animated, to:h2"></p>
```

That's it! You can use anijs to do a lot of more - look around this site, and you'll find many more examples of anijs' amazing versatility - and fun!
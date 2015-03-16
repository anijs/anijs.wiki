Remove animation after function
===============================

After animate something there are three main behaviors: 
- **Hold** the animation class (default behavior)
- **Remove** the **animation** class.
- **Remove** the **event** that triggers the animation.

### Hold animation class

This is the default behavior of AniJS.

Example: 

```xml
    <!-- If click on header do swing animation to header after holds the swing animated class in the element. -->
    <header data-anijs="if: click, do: swing animated">
    <!-- ... -->
    </header>
```

### **Remove** the **animation** class.

AniJS eliminates the classes that defines the animations after these ones are executed.

For this matter AniJS provides a default helper with the function **removeAnim**. This function can be specified by the **after** definition. 

Example: 

```xml
    <!-- If click on header do swing animation to header after remove the swing animation from the element. -->
    <header data-anijs="if: click, do: swing, after: removeAnim">
    <!-- ... -->
    </header>
```

### **Remove** the **event** that triggers the animation.

Using the **$fireOnce** helper function you can fire the interaction events only once.

```html
<button data-anijs="if: click, do: flip animated, after: $fireOnce"></button>
```


The description below is for the older versions of anijs. Using the holdAnimClass function is **no longer necessary** since [v0.9.0](https://github.com/anijs/anijs/releases/tag/v0.9.0). However previous versions are supported.

--------------------------------------------
By default AniJS remove the classes that defines the animations after these ones are executed. If you want to hold it, you may use the function **holdAnimClass**.Read more about [[Hold animation after function]].

The AniJS Language
==========================

## General Syntax

### Sentences
The `data-anijs` attribute should contain one or more **sentences**. If it contains more than one sentence, then each sentence should end with a semicolon: `;`. A sentence is formed by putting together **clauses**.

``` html
<!-- using only one sentence: -->
<tag data-anijs="sentence">

<!-- using multiple sentences: -->
<tag data-anijs="sentence1; sentence2; ...sentenceN;">
```

### Clauses
The clauses that can be used to build AniJS sentences are:

  * `if`(required): should be a valid Javascript **[event](https://developer.mozilla.org/en-US/docs/Web/Events)**, such as 'click', 'scroll', etc. This is the 'trigger' that will cause AniJS to act.
  * `on`: a CSS selector that specifies the element(s) that will receive the event notification, and which AniJS should watch. If nothing is specified - e.g., if there is no 'on' clause in the sentence - then AniJS assumes we want it to watch the element where the sentence is defined.
  * `do` (required): a defined **behaviour**, or 'action' that AniJS should perform.
  * `to`: a CSS selector that specifies the element(s) that will be the target of our 'do' clause behaviour/action. If nothing is specified - e.g., if there is no 'to' clause - then AniJS assumes we want the action to apply to the element where the sentence is defined.
  * `before`: the name of a helper function to be executed before the the behaviour/action (or animation) defined in 'do' starts.
  * `after`: the name of a helper function to be executed after the the behaviour/action (or animation) defined in 'do' ends.
  * `helper`: the name of the helper that contains the 'before' and 'after' functions. If it is not specified, only AniJS' 'default' helper will be loaded. 

Only the 'if' and 'do' clauses are required: all other clauses are optional. We separate clauses inside a sentence with simple commas: `,`.

``` html
<!-- element with one sentence: -->
<tag data-anijs="clause1, clause2, ...clauseN">

<!-- element with 2 sentences: -->
<tag data-anijs-"clause1, clause2, ...clauseN; clause1, clause2, ...clauseN;">
```

## Examples

``` html
<!-- whenever this div is clicked, it toggles the ".red" class on all elements with class ".box" -->
<div data-anijs="if: click, do: $toggleClass red, to: .box">If you click me...</div>

<!-- this header element wobbles when clicked, and 'swings' when the window scrolls -->
<header data-anijs="if: click, do: wobble; if: scroll, on: window, do: swing">...</header>

<!-- this input field wobbles once it receives the focus -->
<input id="name" type="text" data-anijs="if: focus, do: wobble">

<!-- when this div is clicked, it 'vertically flips' elements with the class '.container-box' -->
<div class="demo-square demo1" data-anijs="if: click, do: flipInY, to: .container-box">...</div>

<!-- Advanced Example: when this header is clicked, do bounceIn animation, then execute 'afterFunction' -->
<header data-anijs="if: click, do: bounceIn, after: afterFunction, helper: animationHelperInstance">...</header>
```

We encourage you to browse through our [official website](http://anijs.github.io) as well as through the rest of the documentation to see many more examples of valid, real-world AniJS sentences in use. 